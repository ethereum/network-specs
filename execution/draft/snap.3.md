---
status: experimental
---

# Ethereum Snapshot Protocol (SNAP)

The `snap` protocol runs on top of [RLPx], facilitating the exchange of Ethereum state
snapshots between peers. The protocol is an optional extension for peers supporting (or
caring about) the dynamic snapshot format.

This is a working draft of `snap/3`. The current version is `snap/2`, specified in
[snap.md](../snap.md).

## Overview

The `snap` protocol is designed for semi real-time data retrieval. It's goal is to make
dynamic snapshots of recent states available for peers. The `snap` protocol does not take
part in chain maintenance (block and transaction propagation); and it is **meant to be run
side-by-side with the `eth` protocol**, not standalone (e.g. chain progression is
announced via `eth`).

The protocol itself is simplistic by design (however, the supporting implementation is
not...). At its core, `snap` supports retrieving a contiguous segment of accounts from the
Ethereum state trie, or a contiguous segment of storage slots from one particular storage
trie. Both replies are Merkle proven for immediate verification. In addition batches of
bytecodes can also be retrieved similarly to the `eth` protocol.

The synchronization mechanism the protocol enables is for peers to retrieve and verify all
the account and storage data without downloading intermediate Merkle trie nodes. The final
state trie is reassembled locally.

In `snap/3`, a node does not answer range requests for arbitrary keys. The hash space is
split into windows, and the timestamp of the latest block decides which windows are
active. Nodes answer account and storage range requests only for keys in the active
windows, so the whole state comes around once per cycle (see [State Windows]). A syncing
node needs every key anyway, so it downloads each window while it is active. A node that
wants one particular key, such as a light client using `snap` as a state oracle, has to
wait until that key's window comes around. Because every request lands in the same small
part of the state, a crafted request also cannot make a node read arbitrary state from
disk.

## Relation to `eth`

The `snap` protocol is a *dependent satellite* of `eth` (i.e. to run `snap`, you need to
run `eth` too), not a fully standalone protocol. This is a deliberate design decision:

- `snap` is meant to be a bootstrap aid for newly joining full nodes. By enforcing all
  `snap` peers to also speak `eth`, we can avoid non-full nodes from lingering attached to
  `snap` indefinitely.
- `eth` already contains well established chain and fork negotiation mechanisms, as well
  as remote peer staleness detection during sync. By running both protocols side-by-side,
  `snap` can benefit of all these mechanisms without having to duplicate them.

This *satellite* status may be changed later, but it's better to launch with a more
restricted protocol first and then expand if need be vs. trying to withdraw depended-upon
features.

The `snap` protocol is not an extension / next version of `eth` as it relies on the
availability of a *snapshot* acceleration structure that can iterate accounts and storage
slots linearly. Its purpose is also one specific sync method that might not be suitable
for all clients. Keeping `snap` as a separate protocol permits every client to decide to
pursue it or not, without hindering their capacity to participate in the `eth` protocol.

## Synchronization algorithm

The goal of the protocol is to assemble the complete state of a recent block. Since the
blockchain advances while the state is being downloaded, the sync algorithm has to
continuously re-target newer states. The current target block is called the 'pivot block'.

Synchronization uses two separate processes in parallel to achieve the target state:

- Snapshot download: ranges of state values are requested in key-order, following the
  active windows around the hash space (see [Downloading by window]). The download starts
  at state root `R₀` of the initial pivot block and all responses are verified against
  `R₀`. As the pivot block advances, the current root is updated to `R₁`, ... `Rₙ` from
  the pivot. The state iteration does not restart when the pivot moves, i.e. it keeps
  following the active windows until every window has been downloaded. Contract storage
  and code is fetched concurrently with accounts.

  In isolation, this process would not result in a consistent state because the resulting
  state is a sequence of key-value pairs from states `R₀`, `R₁`, ... `Rₙ`. To make it
  consistent with the final root `Rₙ`, the state has to be patched using BALs:

- BAL application: synchronization continuously fetches BALs of all blocks starting at the
  initial pivot block, and applies their state diff to the state. By doing this, the final
  state is made consistent with all state modifications performed since the sync started.

Essentially, synchronization performs these steps in a loop:

1. Select a pivot `P` (typically `HEAD-64`).
2. Bulk-download flat state at `P` via `GetAccountRange`, `GetStorageRanges` and
   `GetByteCodes`, requesting only keys in the active windows.
3. As the chain advances from `P` to `P+K`, fetch BALs for `P+1..P+K` via
   `GetBlockAccessLists`, verify each against the `block_access_list_hash` of its header,
   and apply the resulting state diff to the partial flat state. `P+K` is then the target
   for any remaining range requests.
4. Repeat step 3 if the pivot advances again during catch-up.
5. Once every window has been downloaded and the flat state is consistent with the latest
   pivot, reconstruct all tries locally and verify the resulting root against the last
   header.

### Downloading by window

A syncing node starts at whichever window is current when it starts. It works through the
active windows that are not done yet, starting with the one that becomes inactive first.
Several windows are pending only at the start and after a pause, such as BAL application.
A node that keeps up with the schedule works on one window at a time, fetching each window
as soon as it becomes active.

A window is one contiguous range of hashes. Fetching it with one request after another,
each starting where the previous one ended, keeps only one peer busy. So the node splits
the window into several ranges and requests them from different peers in parallel.

Storage is fetched according to the size of the contract:

- The storage of a small contract is fetched with `GetStorageRanges` while the contract's
  account window is active.
- The storage of a large contract (see [Large contracts]) is split into one task per
  window, and each task is fetched with a single-account `GetStorageRanges` request while
  that window is active. The node verifies the slots against the contract's storage root
  at the current pivot, which it gets with a single-account `GetAccountRange` request.
  Nodes serve both for large contracts outside the account window, so this does not wait
  for the account window to come around. The node fetches the account again after each
  pivot move. A syncing node can learn the large contracts with `GetLargeContracts` before
  it requests any state. A node that does not may take more than one cycle, as described
  below.

Bytecodes and BALs are not windowed and can be fetched at any time.

A window that becomes inactive before its tasks finish stays pending until it is active
again in the next cycle. A node that keeps up with the schedule finishes in one cycle.

If a large contract was not in any `LargeContracts` reply, the node learns about it only
when a capped `GetStorageRanges` response shows it is large, using the same estimate as
servers. Windows of its storage that became inactive since the node started then wait for
the next cycle, so the download can take up to two cycles. While the contract's account
window is still active, the node **should** use it to fetch those windows, since any of
the contract's slots can be requested then.

### Reorg past the current pivot

If the canonical chain reorgs past the current pivot `P`, the bulk-downloaded state may
contain leaves written by the now-orphaned fork. Let `W` be the common ancestor of the old
and new canonical chains. Recovery:

1. Fetch BALs for `W+1..P` on the orphaned fork via `GetBlockAccessLists`. Requests are
   keyed by block hash, so orphaned BALs are addressable identically to canonical ones,
   provided peers have retained them (see [Data Retention Requirements]).
2. From the orphaned-fork and new-fork BALs, compute the set of accounts and storage slots
   mutated on the orphaned fork but **not** on the new canonical fork. Entries mutated on
   both forks will be overwritten in step 4 and need no special handling.
3. Re-fetch the diverged entries via `GetAccountRange` and `GetStorageRanges` against a
   fresh pivot `P'` on the new canonical chain.
4. Apply BALs for `W+1..P'` on the new canonical fork.

If the orphaned BALs are not retained by any peer, the syncing node **must** discard
partial state and restart synchronization. With the conventional pivot at `HEAD-64`, this
scenario requires a reorg deeper than 64 blocks, which has not occurred on mainnet and is
further bounded by PoS finality.

The re-fetch in step 3 is subject to the window rules, so each diverged entry can only be
re-fetched while its window is active. This can delay the end of synchronization by up to
one cycle.

## State Windows

The hash space is split into `WINDOW_COUNT` windows of equal size. Window `i` holds every
32-byte hash whose top `log2(WINDOW_COUNT)` bits equal `i`. Account hashes and storage
slot hashes are split the same way.

### Parameters

| Name                  | Value | Description                                          |
|-----------------------|-------|------------------------------------------------------|
| `WINDOW_COUNT`        | 1024  | Windows the hash space is split into, a power of two |
| `WINDOW_DURATION`     | 12    | Seconds of block time each window stays current      |
| `WINDOW_SLACK`        | 4     | Windows served on each side of the current one       |
| `LARGE_STORAGE_BYTES` | TBD   | Storage size above which a contract is large         |
| `MIN_ESTIMATE_BYTES`  | 65536 | Fewest slot bytes a response needs for an estimate   |

All values are placeholders until they are measured on mainnet. With these values a cycle
takes 12288 seconds (about 3.4 hours), and each window is active for 108 seconds of it.

### Window schedule

Nodes do not exchange any messages to agree on a window. Every node computes it from the
timestamp of its latest block, with the formula below and the parameters above. Nodes
follow the same chain, so all nodes with the same latest block compute the same window. A
serving node uses the window to decide which requests to answer, and a syncing node uses
it to decide which ranges to request.

The latest block is the newest block header the node knows of. For a synced node it is the
head of its chain. A syncing node has not imported recent blocks yet, so it uses the
newest head its consensus client has sent it, the same head its pivot is chosen from.

With `t` the timestamp of the latest block in seconds, the current window is:

```
current_window(t) = floor(t / WINDOW_DURATION) mod WINDOW_COUNT
```

The current window moves to the next one every `WINDOW_DURATION` seconds of block time and
wraps from `WINDOW_COUNT - 1` back to `0`, so the windows sweep the hash space in key
order once per cycle.

The window only moves when a new block arrives, by the number of multiples of
`WINDOW_DURATION` that the timestamp passed since the previous block. With slots shorter
than `WINDOW_DURATION`, some blocks leave the window in place, and after missed slots a
block can move it by more than one. On average it still moves once per `WINDOW_DURATION`
seconds, so the cycle length does not depend on the slot duration.

The active windows are the current window and `WINDOW_SLACK` windows on each side of it,
wrapping around:

```
active_windows(t) = { (current_window(t) + j) mod WINDOW_COUNT
                      : -WINDOW_SLACK <= j <= WINDOW_SLACK }
```

A hash is active if its window is active. Each window comes around once per cycle of
`WINDOW_COUNT * WINDOW_DURATION` seconds and stays active for about
`(2 * WINDOW_SLACK + 1) * WINDOW_DURATION` seconds of it. For an active hash `h`, the end
of the active range from `h` is the last hash before the first inactive hash after `h`, or
the top of the hash space if there is none.

Nodes **must** compute the active windows from their own latest block, not from the block
of the requested state root. Two nodes compute different windows only when their latest
blocks differ, for example when one of them has not received the newest block yet.
Differences of less than `WINDOW_SLACK * WINDOW_DURATION` seconds of block time are
absorbed by the slack: the window a requester thinks is current is still active on the
server. A requester that gets `RequestRefused` (reason `0`) can compare the window in the
reply with its own to tell whether that peer is behind or ahead of it.

For example, with the values above, if the latest block has the timestamp
`t = 1797000000`, the current window is `floor(1797000000 / 12) mod 1024 = 240`. Window
240 holds the hashes from `0x3c00...00` to `0x3c3f...ff`. The active windows are 236 to
244, so every node answers requests for hashes from `0x3b00...00` to `0x3d3f...ff`. With
12 second slots the next block has the timestamp 1797000012, so the current window becomes
241 and the active windows 237 to 245.

### Serving rules

`GetAccountRange` and `GetStorageRanges` are windowed: a node only answers them for active
keys, with exceptions for large contracts, as described for each message. A node
**should** check the window before it reads any state, so that a refused request costs no
disk access. A request outside the active windows is answered with `RequestRefused`, not
with an empty reply, because an empty reply means the node does not have the requested
state.

`GetByteCodes`, `GetBlockAccessLists` and `GetLargeContracts` are not windowed.

### Large contracts

Normally a contract's storage can only be fetched while its account window is active. A
few contracts hold far more storage than a node can download in that time. For those, two
exceptions apply:

- A single-account `GetStorageRanges` request is also served when `startingHash` is
  active, so their storage is spread over the whole cycle the same way the account space
  is.
- A single-account `GetAccountRange` request is served at any time, so a requester can
  learn the contract's storage root at the current pivot.

Slot hashes are spread evenly over the hash space, so each window holds about
`1 / WINDOW_COUNT` of a large contract's slots. While a window is active, a syncing node
fetches the slots of each large contract that fall in that window, and after one cycle it
has all of them. For example, with the values above, a contract with 10 GB of storage has
about 10 MB of slots in each window, which a node can fetch in the 108 seconds the window
is active, while the full 10 GB could not be fetched during its account window alone. This
also keeps the work even across the cycle: without the split, the window holding a large
contract's account would carry all of its storage.

Each node keeps an in-memory set of large contracts, and only applies these exceptions to
contracts in it.

- A node **should** add a contract to the set when its estimated storage size exceeds
  `LARGE_STORAGE_BYTES`. A node can estimate the size whenever it serves a capped
  `GetStorageRanges` response with at least `MIN_ESTIMATE_BYTES` of slots. If the response
  carries `b` bytes of slots from the requested starting hash `s` to the last returned
  slot hash `l`, the estimate is `b * 2^256 / (l - s + 1)`.
- A node **may** seed the set from its own sync and **may** persist it across restarts.
  The set starts empty and only fills as the node serves syncing peers, so both help after
  a restart.

Rationale:

- Requests are restricted, rather than replaced by a stream of the state pushed by the
  server. A stream would need a way to turn it on and off and to agree on its rate. With
  windowed requests a synced node sends no requests and receives nothing, and flow control
  stays with the requester through the byte limit.
- Every node has to serve the same windows at the same time. If each node chose its own
  offset, a requester could ask a few nodes until it found one serving its key. The
  timestamp of the latest block gives every node the same windows without coordination.
  Block validation does not use the local clock, and deriving the windows from it would
  make an accurate clock a new requirement. The timestamp is used instead of the slot
  number so the schedule needs no per-network constants and keeps the same cycle length if
  the slot duration changes.
- The window does not depend on the requested state root. A requester can name any of the
  128 recent roots a node keeps, so a window derived from the root would let it pick the
  root whose window holds its key.
- `WINDOW_SLACK` covers the pause while BALs are applied after a pivot move, and nodes
  whose latest blocks differ. A syncing node that pauses for less than
  `WINDOW_SLACK * WINDOW_DURATION` loses nothing, and a node ahead of the schedule can
  fetch up to `WINDOW_SLACK` windows early. The cost is that the active range is
  `(2 * WINDOW_SLACK + 1) / WINDOW_COUNT` of the state (about 0.9% with the values above).
  For a given cycle length and slack in seconds, this is about twice the slack over the
  cycle length, so smaller windows do not shrink it much.
- The cycle length is a floor on sync time, since no node can finish faster than one
  cycle. It is also the longest a requester waits for a key. A node too slow to finish
  each window while it is active picks up the rest in later cycles. The cycle should be
  close to the time a well-provisioned node needs to download the state.
- A power-of-two `WINDOW_COUNT` makes the window of a hash its top bits, so the check is a
  prefix comparison that needs no state.
- Bytecodes are not windowed because code is content-addressed. A requester can only ask
  for code once it has the account holding its hash, and accounts are windowed. Windowing
  code by hash would also add up to a cycle to sync, since the code hashes of accounts
  downloaded late in the cycle fall into windows that are no longer active.
- The large contract set is built locally because contracts grow over time and a fixed
  list would need updating.
- The large contract exceptions only apply to contracts in the set. Without that limit,
  `GetAccountRange` would return any account at any time, which is what the windows are
  meant to prevent, and a stream of single-account requests for different contracts would
  read from random parts of the state. With the set in memory, a node refuses those
  requests without reading from disk.
- Small responses are not used for the estimate because the requester chooses
  `startingHash` and `responseBytes`. A request for one slot, with `startingHash` set to
  that slot's hash, would make any contract look large. A requester can still choose where
  a larger sample starts, but with hundreds of slots in it the estimate stays close to the
  true size, because slot hashes are uniformly distributed.
- The set needs no size limit. Only contracts with more than `LARGE_STORAGE_BYTES` of
  storage can enter it, so it holds fewer entries than the total storage size divided by
  `LARGE_STORAGE_BYTES`. If `LARGE_STORAGE_BYTES` is about what a node downloads while one
  window is active, and the cycle is about the time to download the whole state, that is
  at most about `WINDOW_COUNT / (2 * WINDOW_SLACK + 1)` contracts (113 with the values
  above).
- When many nodes sync from few servers, for example after a large outage, all of them
  request the same windows at the same time. Bandwidth grows with the number of syncing
  nodes, but each server's disk reads stay within the active range and the matching
  windows of the large contracts.

Caveats:

- A node that ignores the windows can still serve any key. Windows only stop honest nodes
  from acting as a state oracle.
- The protection only holds once nodes stop serving range requests on `snap/1` and
  `snap/2`. A node that also serves those versions still answers range requests for any
  key there.
- A node whose latest block lags the chain by more than `WINDOW_SLACK * WINDOW_DURATION`
  seconds gets refusals near the edges of the active range, or serves windows that other
  nodes no longer serve. `RequestRefused` carries the node's current window so a requester
  can detect the offset.
- The window does not move while no blocks are produced. A gap between blocks longer than
  `(2 * WINDOW_SLACK + 1) * WINDOW_DURATION` seconds can move the window past windows that
  were never active, and those wait for the next cycle.

## Data format

The accounts in the `snap` protocol are analogous to the Ethereum RLP consensus encoding
(same fields, same order), but in a **slim** format:

- The code hash is the empty string (`0x80`) instead of `Keccak256("")`
- The root hash is the empty string (`0x80`) instead of `Hash(<empty trie>)`

This is done to avoid having to transfer the same 32+32 bytes for all plain accounts over
the network.

## Data Retention Requirements

Peers serving snap must retain BALs for both canonical and non-canonical blocks within the
retention window defined in [EIP-7928] (at least the weak subjectivity period). Retention
of non-canonical BALs is what enables the reorg-recovery procedure above; without it, a
deep reorg would force a sync restart.

Snapshot data served by `GetAccountRange`, `GetStorageRanges` must be made available for
the last 128 blocks.

## Protocol Messages

### GetAccountRange (0x00)

`[reqID: P, rootHash: B_32, startingHash: B_32, limitHash: B_32, responseBytes: P]`

Requests an unknown number of accounts from a given account trie, starting at the
specified account hash and capped by the maximum allowed response size in bytes. The
intended purpose of this message is to fetch a large number of subsequent accounts from a
remote node and reconstruct a state subtrie locally.

- `reqID`: Request ID to match up responses with
- `rootHash`: Root hash of the account trie to serve
- `startingHash`: Account hash of the first to retrieve
- `limitHash`: Account hash after which to stop serving data
- `responseBytes`: Soft limit at which to stop returning data

Notes:

- Nodes **must** always respond to the query.
- If the node does **not** have the state for the requested state root, it **must** return
  an empty reply. It is the responsibility of the caller to query a state not older than
  128 blocks.
- The responding node is allowed to return **less** data than requested (own QoS limits),
  but the node **must** return at least one account. If no accounts exist between `startingHash` and `limitHash`, then
  the first (if any) account **after** `limitHash` must be provided.
- The responding node **must** Merkle prove the starting hash (even if it does not exist)
  and the last returned account (if any exists after the starting hash).
- The responding node **must** only serve accounts in its active windows (see
  [State Windows]). If `startingHash` is active, the node serves accounts from
  `startingHash` towards `limitHash` as usual, but stops at the end of the active range
  from `startingHash`, even if `limitHash` lies further. The one account it may return
  beyond that point is for an empty range: if no account exists between `startingHash` and
  that end, it returns the next account after it, as the rule above for empty ranges
  requires.
- If `startingHash` is not active, the node serves the request only if `startingHash`
  equals `limitHash` and is in the node's large contract set (see [Large contracts]). The
  response is then that one account and its proof. If `startingHash` equals `limitHash`
  but is not in the set, the node **must** reply with `RequestRefused` (reason `1`).
  Otherwise it **must** reply with `RequestRefused` (reason `0`).

Rationale:

- The starting account is identified deliberately by hash and not by address. As the
  accounts in the Ethereum Merkle trie are sorted by hash, the address is irrelevant. In
  addition, there is no consensus requirement for full nodes to be aware of the address
  pre-images.
- The response is capped by byte size and not by number of accounts, because it makes the
  network traffic more deterministic.
- The single large account exception is how a requester learns a large contract's storage
  root after a pivot move. BAL application leaves the storage roots in the requester's
  flat state stale, since BALs carry slot values and not storage roots. In `snap/2` the
  requester fetches the account again, which needs this exception once the account's
  window is inactive.

Caveats:

- When requesting accounts from a starting hash, malicious nodes may skip ahead and return
  a gapped reply. Such a reply would cause sync to finish early with a lot of missing data.
  Proof of non-existence for the starting hash prevents this attack, completely covering
  the range from start to end.
- No special signaling is needed if there are no more accounts after the last returned
  one, as the attached Merkle proof for the last account will have all trie nodes right of
  the proven path zero.
- The first account after an empty range can lie outside the active range. It is fixed by
  the window, not chosen by the requester, so it cannot be used to target a key.
- A large contract's account can be fetched at any time. This is limited to the contracts
  in the node's set, which are few and well known.

### AccountRange (0x01)

`[reqID: P, accounts: [[accHash: B_32, accBody: B], ...], proof: [node_1: B, node_2, ...]]`

Returns a number of consecutive accounts and the Merkle proofs for the entire range
(boundary proofs). The left-side proof must be for the requested origin hash (even if an
associated account does not exist) and the right-side proof must be for the last returned
account.

- `reqID`: ID of the request this is a response for
- `accounts`: List of consecutive accounts from the trie
  - `accHash`: Hash of the account address (trie path)
  - `accBody`: Account body in slim format
- `proof`: List of trie nodes proving the account range

Notes:

- If the account range is the entire state (requested origin was `0x00..0` and all
  accounts fit into the response), no proofs should be sent along the response. This is
  unlikely for accounts, but since it's a common situation for storage slots, this clause
  keeps the behavior the same across both.

### GetStorageRanges (0x02)

`[reqID: P, rootHash: B_32, accountHashes: [B_32], startingHash: B, limitHash: B, responseBytes: P]`

Requests the storage slots of multiple accounts' storage tries. Since certain contracts
have huge state, the method can also request storage slots from a single account, starting
at a specific storage key hash. The intended purpose of this message is to fetch a large
number of subsequent storage slots from a remote node and reconstruct a state subtrie
locally.

- `reqID`: Request ID to match up responses with
- `rootHash`: Root hash of the account trie to serve
- `accountHashes`: Account hashes of the storage tries to serve
- `startingHash`: Storage slot hash of the first to retrieve
- `limitHash`: Storage slot hash after which to stop serving
- `responseBytes`: Soft limit at which to stop returning data

Notes:

- Nodes **must** always respond to the query.
- If the node does **not** have the state for the requested state root or for **any**
  requested account hash, it **must** return an empty reply. It is the responsibility of
  the caller to query a state not older than 128 blocks; and the caller is expected to
  only ever query existing accounts.
- The responding node is allowed to return **less** data than requested (serving QoS
  limits), but the node **must** return at least one slot, unless none exists.
- If multiple accounts' storage is requested, serving nodes should reply with the entire
  storage ranges (thus no Merkle proofs needed), up to the first contract which exceeds
  the packet limit. If the last included storage range does not fit entirely, a Merkle
  proof **must** be attached to that and **only** that.
- If a single account's storage is requested, serving nodes should only return slots
  starting with the requested starting hash, up to the last one or until the packet fills
  up. If the entire storage range is not being returned, a Merkle proof **must** be
  attached.
- If a proof is attached, the responding node **must** Merkle prove the starting hash
  (even if it does not exist) and the last returned slot (if any exists after the starting
  hash).
- The responding node **must** only serve accounts in its active windows (see
  [State Windows]). If the first hash in `accountHashes` is active, it serves the
  requested accounts in order and **must** stop before the first account hash that is not
  active. The slots of a served account are not windowed, so a requester can fetch any
  part of an active account's storage.
- If the first hash in `accountHashes` is not active, the node serves the request only if
  it names a single account that is in the node's large contract set and `startingHash` is
  active (an empty `startingHash` counts as the zero hash). The node then serves slots
  from `startingHash` towards `limitHash` as usual, but stops at the end of the active
  range from `startingHash`, even if `limitHash` lies further. The one slot it may return
  beyond that point is for an empty range: if no slot exists between `startingHash` and
  that end, it returns the next slot after it. If the request names a single account with
  an active `startingHash` but the account is not in the set, the node **must** reply with
  `RequestRefused` (reason `1`). Otherwise it **must** reply with `RequestRefused` (reason
  `0`).

Rationale:

- The response is capped by byte size and not by number of slots, because it makes the
  network traffic more deterministic.
- The request supports querying multiple contracts at the same time as most storage tries
  are in the order of 100s of bytes. Querying these individually would produce a lot of
  network round trips.
- The single large account exception serves a large contract by the window of each slot
  hash, so its storage is spread over the whole cycle instead of being limited to its
  account window (see [Large contracts]).

Caveats:

- When requesting storage slots from a starting hash, malicious nodes may skip ahead and
  return a prefix-gapped reply. Such a reply would cause sync to finish early with a lot
  of missing data. Proof of non-existence for the starting hash prevents this attack,
  completely covering the range from start to end.
- Although serving nodes should respect the response limit requested by the caller, it is
  valuable to slightly force the limit (consider it soft only) when adding the last
  contract to avoid having to split it and prove it.
- No special signaling is needed if there are no more slots after the last returned one,
  as the attached Merkle proof for the last slot will have all trie nodes right of the
  proven path zero.
- While a large contract's account window is active, any part of its storage can be read
  through this message, so crafted requests can reach anywhere in that contract's storage
  for that time. This is what lets a syncing node that finds a large contract late fetch
  the windows of its storage that are no longer active.
- A slot of a large contract can be read in two windows per cycle: its account's window
  and its own window. The contract's account can be read at any time, but its slots
  cannot.

### StorageRanges (0x03)

`[reqID: P, slots: [[[slotHash: B_32, slotData: B], ...], ...], proof: [node_1: B, node_2, ...]]`

Returns a number of consecutive storage slots for the requested account (i.e. list of list
of slots) and optionally the Merkle proofs for the last range (boundary proofs) if it only
partially covers the storage trie. The left-side proof must be for the requested origin
slots (even if it does not exist) and the right-side proof must be for the last returned
slots.

- `reqID`: ID of the request this is a response for
- `slots`: List of list of consecutive slots from the trie (one list per account)
  - `slotHash`: Hash of the storage slot key (trie path)
  - `slotData`: Data content of the slot
- `proof`: List of trie nodes proving the slot range

Notes:

- If the slot range is the entire storage state, no proofs will be sent along the response.

### GetByteCodes (0x04)

`[reqID: P, hashes: [hash1: B_32, hash2: B_32, ...], bytes: P]`

Requests a number of contract byte-codes by hash. This is analogous to the `eth/63`
`GetNodeData`, but restricted to only bytecode to break the generality that causes issues
with database optimizations. The intended purpose of this request is to allow retrieving
the code associated with accounts retrieved via GetAccountRange.

- `reqID`: Request ID to match up responses with
- `hashes`: Code hashes to retrieve the code for
- `bytes`: Soft limit at which to stop returning data

*This functionality was duplicated into `snap` from `eth/65` to permit `eth` long term to
become a chain maintenance protocol only and move synchronization primitives out into
satellite protocols only.*

Notes:

- Nodes **must** always respond to the query.
- The returned codes **must** be in the request order.
- The responding node is allowed to return **less** data than requested (serving QoS
  limits), but the node **must** return at least one bytecode, unless none requested are
  available, in which case it **must** answer with an empty response.
- If a bytecode is unavailable, the node **must** skip that slot and proceed to the next
  one. The node **must not** return `nil` or other placeholders.
- This message is not windowed (see [State Windows]).

Rationale:

- The response is capped by byte size and not by number of slots, because it makes the
  network traffic more deterministic, as contract sizes can vary randomly up to 24KB with
  current consensus rules.
- By retaining the original request order and skipping unavailable bytecodes, the
  requesting node can differentiate between unavailable data (gaps in the hashes) and QoS
  limitations (missing suffix).

Caveats:

- Implementations are free to request as many or as few bytecodes in a single request, but
  they should keep in mind that requesting too few results in wasted time due to network
  latency; but requesting too many results in wasted bandwidth if the response doesn't
  fit. Average (unique) contract size on mainnet is about 5-6KB, so `bytes / 6KB` is a
  good heuristic for the number of codes to request in a single packet (e.g. for 512KB
  desired response size, 80-100 bytecodes per request is a good choice).

### ByteCodes (0x05)

`[reqID: P, codes: [code1: B, code2: B, ...]]`

Returns a number of requested contract codes. The order is the same as in the request, but
there might be gaps if not all codes are available or there might be fewer if QoS limits
are reached.

### GetBlockAccessLists (0x08)

`[reqID: P, hashes: [hash1: B_32, hash2: B_32, ...], bytes: P]`

Requests block access lists by block hash. The intended purpose of this message is to
obtain the per-block state-diff data needed to catch up the flat state during pivot
advancement and to recover from reorgs past the current pivot.

- `reqID`: Request ID to match up responses with
- `hashes`: Block hashes of the BALs to retrieve
- `bytes`: Soft limit at which to stop returning data

Notes:

- Nodes **must** always respond to the query.
- Requests are keyed by block hash, so canonical and non-canonical (orphaned) BALs are
  served through the same message. Serving nodes **should** retain non-canonical BALs
  within the retention window defined in [EIP-7928] so that syncing nodes can recover from
  reorgs past their pivot.
- BALs are only available for blocks after [EIP-7928] activation and within the retention
  window. For any requested hash outside this range, see the corresponding response
  semantics in [BlockAccessLists](#blockaccesslists-0x09).
- The responding node is allowed to return **less** data than requested (own QoS limits,
  or to honour `bytes`), truncating from the tail. The returned entries **must** preserve
  request order.
- This message is not windowed (see [State Windows]).

Rationale:

- Responses are byte-capped to keep network traffic deterministic, consistent with the
  other `snap` messages.
- Block hash, not block number, is the request key, because it disambiguates canonical and
  orphaned blocks; both are addressable through a single message without a separate fork
  qualifier.

### BlockAccessLists (0x09)

`[reqID: P, bals: [bal1: B, bal2: B, ...]]`

Returns the requested block access lists in request order. Each `bal_i` corresponds
positionally to `hashes[i]` from the request.

- `reqID`: ID of the request this is a response for
- `bals`: List of BALs in request order

Notes:

- If a BAL is unavailable (pruned, never seen, or beyond the retention window), the
  response **must** contain the RLP empty string (`0x80`) at that position. Unlike
  `ByteCodes` (0x05), the protocol does **not** collapse unavailable entries; positional
  correspondence with the request is required.
- The responding node is allowed to truncate from the tail to respect the size limit. The
  recommended soft limit for a single response is 2 MiB.
- Each `bal_i` is the RLP-encoded BAL. It is valid if and only if `keccak256(bal_i)`
  equals the `block_access_list_hash` field of the header identified by `hashes[i]`; see
  [EIP-7928] for the BAL encoding.

Rationale:

- Positional empty placeholders (rather than collapsing as `ByteCodes` does) preserve the
  request-to-response mapping without an extra index lookup. BALs are large enough that a
  one-byte `0x80` placeholder is negligible overhead.
- Application order matters for correctness: BALs **must** be applied in strict block
  order against the correct fork, with each BAL hash verified before application. A
  wrong-fork or out-of-order BAL produces an invalid state root, detected at the final
  root check.

Caveats:

- A peer that returns a BAL whose `keccak256(rlp.encode(bal))` does not match the header
  commitment is misbehaving; the syncing node **should** disconnect from or deprioritize
  such peers.
- Peers that return empty entries for blocks that should be available may be misbehaving
  or may have pruned data legitimately. Implementations should track peer reliability and
  deprioritize unreliable peers rather than treating a single empty entry as adversarial.

### GetLargeContracts (0x0a)

`[reqID: P, responseBytes: P]`

Requests the node's large contract set. The intended purpose of this message is to let a
syncing node schedule the storage of large contracts from its first window, instead of
learning about each one when its account window comes around.

- `reqID`: Request ID to match up responses with
- `responseBytes`: Soft limit at which to stop returning data

Notes:

- Nodes **must** always respond to the query.
- This message is not windowed. It returns only account hashes, which carry no state.
- The responding node is allowed to return a subset of its set to honour `responseBytes`.

### LargeContracts (0x0b)

`[reqID: P, accountHashes: [hash1: B_32, hash2: B_32, ...]]`

Returns account hashes from the node's large contract set.

- `reqID`: ID of the request this is a response for
- `accountHashes`: Account hashes of large contracts

Notes:

- The list is a hint, and other nodes may hold different sets. A requester **must** handle
  `RequestRefused` (reason `1`) by trying other peers, or by fetching that contract's
  storage with `GetStorageRanges` while its account window is active.

Caveats:

- A peer can list small contracts or leave large ones out. The first costs the requester
  refused requests, and the second costs it up to one extra cycle. Requesters **should**
  ignore a reply with more than `WINDOW_COUNT / (2 * WINDOW_SLACK + 1)` entries, the limit
  on the set from [Large contracts]. If an honest set is ever larger than that, ignoring
  it only costs the extra cycle for those contracts.

### RequestRefused (0x0c)

`[reqID: P, reason: P, window: P]`

Response to a windowed request (`GetAccountRange` or `GetStorageRanges`) that the node
will not serve.

- `reqID`: ID of the request this is a response for
- `reason`: Why the request was refused
  - `0`: the requested keys are outside the node's active windows
  - `1`: the request could only be served for a large contract, and the account is not in
    the node's large contract set
- `window`: The node's current window

Notes:

- A node **must not** send `RequestRefused` in response to a message that is not windowed.
- A requester **must not** treat `RequestRefused` as the node lacking the requested state.
  The empty reply keeps that meaning.
- A requester **should** treat an unknown `reason` like reason `0`.

Rationale:

- In `snap/2` an empty reply means the node does not have the requested state, and
  requesters stop asking that node for state. A request outside the active windows needs a
  different answer, one that means "ask again later".
- The node's current window lets the requester detect that the node's latest block differs
  from its own and adjust which windows it requests from that node.

## Open Questions

- Parameter values. `WINDOW_COUNT`, `WINDOW_DURATION`, `WINDOW_SLACK` and
  `LARGE_STORAGE_BYTES` are placeholders. Sizing them needs three mainnet measurements:
  how long BAL application takes after a pivot move (sets the slack), how long a
  well-provisioned node takes to download the state (sets the cycle), and the size
  distribution of storage tries (sets the large contract threshold).
- Proof of serving. Windows make it possible to check that a peer stores state instead of
  relaying requests to other nodes. A node could challenge a peer for the value at a key
  derived from both node IDs and the current window, placed outside the active range.
  Honest nodes refuse that key to everyone, so a relaying peer has nowhere to get it. The
  challenger checks the answer against its own state.
- Syncing peers. A syncing node cannot answer a challenge for state it has not downloaded
  yet. It should hold every window that became inactive since it connected, so challenges
  to syncing peers could be limited to those windows.

## Change Log

### snap/3 (draft)

- Range requests are only served for keys in the active windows, which move around the
  hash space with the timestamp of the latest block. See [State Windows].
- `GetAccountRange` and `GetStorageRanges` serve large contracts outside their account
  window. See [Large contracts].
- Added `GetLargeContracts` (0x0a) and `LargeContracts` (0x0b).
- Added `RequestRefused` (0x0c).
- Synchronization: state is downloaded in window order and takes at least one cycle.

### snap/2 ([EIP-8189], June 2026)

- Added `GetBlockAccessLists` (0x08) and `BlockAccessLists` (0x09).
- Removed `GetTrieNodes` (0x06) and `TrieNodes` (0x07); IDs reserved.
- Synchronization: replaced iterative trie healing with BAL application.
- Retention: serving peers retain BALs for canonical and non-canonical blocks within the
  [EIP-7928] retention window.

### snap/1 (November 2020)

Version 1 was the introduction of the snapshot protocol.
Also see the [initial snap-sync announcement].

[RLPx]: ../../transport/rlpx.md
[Data Retention Requirements]: #data-retention-requirements
[Downloading by window]: #downloading-by-window
[State Windows]: #state-windows
[Large contracts]: #large-contracts
[initial snap-sync announcement]: https://blog.ethereum.org/2020/07/17/ask-about-geth-snapshot-acceleration/
[EIP-7928]: https://eips.ethereum.org/EIPS/eip-7928
[EIP-8189]: https://eips.ethereum.org/EIPS/eip-8189
