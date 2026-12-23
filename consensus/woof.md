---
status: experimental
---

# WOOF: Fast leanVM Proof Broadcast

WOOF (**W**aggle Pr**oof**s) is the protocol that broadcasts attestation aggregates and
their leanVM proofs between consensus-layer nodes in the post-quantum fork (the PQ fork),
in which validators sign with leanXMSS, a hash-based signature scheme. It runs on
[Waggle](../broadcast/waggle.md), and replaces the `beacon_aggregate_and_proof` [gossipsub
topic](./beacon.md#global-topics).

<!-- toc start -->

- [Overview](#overview)
- [Definitions](#definitions)
- [Commitment](#commitment)
- [Chunking](#chunking)
- [Networking](#networking)
  - [Topic](#topic)
  - [Messages](#messages)
- [Aggregate state](#aggregate-state)
- [Validation](#validation)
- [Header](#header)
- [Dissemination](#dissemination)
- [Security considerations](#security-considerations)
- [Open questions](#open-questions)

<!-- toc end -->

## Overview

An aggregator proves the leanXMSS signatures of its committee with a leanVM proof.
Gossipsub handles messages as large as these proofs poorly: duplicates that are in flight
are hard to cancel, and a node must download the full message before it can forward any of
it.

In WOOF, the aggregator splits the proof into `TOTAL_PROOF_CHUNKS` chunks, builds a Merkle
tree over them, and signs an `AggregateHeader` that holds its root in place of the proof.
One signature thus commits to the aggregate and to every chunk of its proof. Peers push
chunks to each other, announce and request them until each of them holds every chunk, and
verify each chunk with an inclusion proof against the signed root. The signed header, most
of which is the signature, is sent to a peer along with a chunk, and only while that peer
may not hold it yet.

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to
be interpreted as described in RFC 2119 and RFC 8174.

## Definitions

In this document, the proof is the `AttestationProof` of an aggregate, the header is its
`SignedAggregateHeader`, and the aggregate is both together. The attesters of an aggregate
are the validators whose signatures it aggregates.

`hash` is SHA-256, and `serialize` and `hash_tree_root` are SSZ serialization and
merkleization. `MAXIMUM_GOSSIP_CLOCK_DISPARITY` and `max_compressed_len` are defined in
[beacon.md](./beacon.md).

The beacon chain of the PQ fork defines the following, which WOOF uses as is:

- the basic types `Slot`, `ValidatorIndex` and `Root`;
- `Attestation`, the aggregate without its proof, and `AttestationProof`, a byte list of
  at most `MAX_STARK_PROOF_SIZE` bytes;
- `XMSSSignature`, the signature domain `DOMAIN_AGGREGATE_AND_PROOF`, and how validators
  sign and verify messages with leanXMSS;
- the committees of each slot and the aggregators of each committee, given by the beacon
  state;
- when an aggregator broadcasts its aggregate, and how a node verifies a proof and accepts
  an aggregate;
- `MIN_ATTESTATION_INCLUSION_DELAY_PQ`, the number of slots between an attestation and the
  first block that can include it.

WOOF defines the following parameters and types. The parameters that tune the
dissemination are listed in [Dissemination](#dissemination).

| Constant                            | Value                                        | Description                              |
|-------------------------------------|----------------------------------------------|------------------------------------------|
| `TOTAL_PROOF_CHUNKS`                | `64`                                         | Number of chunks a proof is split into   |
| `PROOF_CHUNK_INCLUSION_PROOF_DEPTH` | `6`                                          | Depth of the Merkle tree over the chunks |
| `MAX_PROOF_CHUNK_SIZE`              | `MAX_STARK_PROOF_SIZE // TOTAL_PROOF_CHUNKS` | Maximum size of a chunk, in bytes        |

| Name         | SSZ equivalent                   | Description                                            |
|--------------|----------------------------------|--------------------------------------------------------|
| `ChunkIndex` | `uint8`                          | Index of a chunk, `0` through `TOTAL_PROOF_CHUNKS - 1` |
| `Chunk`      | `ByteList[MAX_PROOF_CHUNK_SIZE]` | Contiguous slice of the serialized `AttestationProof`  |

## Commitment

The aggregator signs an `AggregateHeader`, which holds the aggregate and a commitment to
its chunked proof:

```python
class AggregateHeader(Container):
    aggregator_index: ValidatorIndex
    aggregate: Attestation
    proof_chunks_root: Root


class SignedAggregateHeader(Container):
    message: AggregateHeader
    signature: XMSSSignature
```

`SignedAggregateHeader` replaces `SignedAggregateAndProof`, the message of the
`beacon_aggregate_and_proof` gossipsub topic, which held the full proof and which nodes no
longer broadcast.

`proof_chunks_root` is computed by `compute_proof_chunks_root`, see [Chunking](#chunking).
The aggregator signs the `AggregateHeader` with its leanXMSS key under
`DOMAIN_AGGREGATE_AND_PROOF`, as it signed the `AggregateAndProof` it replaces. This one
signature thus commits to the attestation data, the aggregation bits, the aggregator and,
through `proof_chunks_root`, every chunk of the proof.

An aggregator MUST NOT sign two different `AggregateHeader`s for the same slot: a node
holds the header of only one of them, so a second one splits the nodes between two sets of
chunks that do not complete each other.

## Chunking

The aggregator MUST derive the chunks, and therefore `proof_chunks_root`, as follows. As
`AttestationProof` is a `ByteList`, its serialization is the bytes of the proof, without a
length prefix, so a chunk is at most `MAX_PROOF_CHUNK_SIZE` bytes. No padding is added:
the last non-empty chunk can be shorter, and trailing chunks can be empty.

```python
def compute_proof_chunks(
    proof: AttestationProof,
) -> Vector[Chunk, TOTAL_PROOF_CHUNKS]:
    data = serialize(proof)
    chunk_size = (len(data) + TOTAL_PROOF_CHUNKS - 1) // TOTAL_PROOF_CHUNKS
    chunks = []
    for i in range(TOTAL_PROOF_CHUNKS):
        start = i * chunk_size
        chunks.append(Chunk(data[start:start + chunk_size]))
    return chunks


def compute_proof_chunks_root(proof: AttestationProof) -> Root:
    leaves = Vector[Bytes32, TOTAL_PROOF_CHUNKS](
        [hash(chunk) for chunk in compute_proof_chunks(proof)]
    )
    return hash_tree_root(leaves)
```

The Merkle tree has the hashes of the `TOTAL_PROOF_CHUNKS` chunks as its leaves, and
`proof_chunks_root` as its root. Each chunk is disseminated in a `ProofChunk`, along with
its index and its inclusion proof:

```python
class ProofChunk(Container):
    index: ChunkIndex
    chunk: Chunk
    chunk_inclusion_proof: Vector[Bytes32, PROOF_CHUNK_INCLUSION_PROOF_DEPTH]
```

`chunk_inclusion_proof` is the Merkle branch of the chunk's leaf, from the sibling of the
leaf up to the child of the root:

```python
def is_valid_merkle_branch(
    leaf: Bytes32,
    branch: Sequence[Bytes32],
    depth: int,
    index: int,
    root: Root,
) -> bool:
    value = leaf
    for i in range(depth):
        if (index >> i) & 1:
            value = hash(branch[i] + value)
        else:
            value = hash(value + branch[i])
    return value == root


def verify_proof_chunk_inclusion_proof(
    proof_chunk: ProofChunk,
    proof_chunks_root: Root,
) -> bool:
    return is_valid_merkle_branch(
        leaf=hash(proof_chunk.chunk),
        branch=proof_chunk.chunk_inclusion_proof,
        depth=PROOF_CHUNK_INCLUSION_PROOF_DEPTH,
        index=proof_chunk.index,
        root=proof_chunks_root,
    )
```

Receivers concatenate chunks `0` through `TOTAL_PROOF_CHUNKS - 1` and deserialize the
result as an `AttestationProof`.

## Networking

WOOF removes the `beacon_aggregate_and_proof` gossipsub topic. Nodes MUST NOT subscribe to
it or publish on it under the fork digests of the fork that activates WOOF and of later
forks. Aggregates are instead disseminated over Waggle, on the Waggle topic
`beacon_aggregate_and_proof`.

[Waggle](../broadcast/waggle.md) is the libp2p publish-subscribe protocol for objects that
peers reconstruct incrementally from pieces, with the protocol ID `/waggle/1.0`. Nodes
MUST implement it as specified, and this document assumes familiarity with that
specification. Each Waggle message is about one object, and carries its `objectID` and,
optionally, `piecesMetadata` and `pieces`. Waggle leaves the meaning of these fields to
the application, and neither validates nor forwards messages itself. The following
sections define them for aggregates, along with how nodes validate and disseminate them.

### Topic

The topic ID is the UTF-8 encoding of
`/eth2/{fork_digest}/beacon_aggregate_and_proof/ssz_snappy`, with `fork_digest` formatted
as in [gossipsub topic names](./beacon.md#topics-and-messages). Nodes subscribe to and
unsubscribe from the topic of each fork digest as they do for gossipsub topics around fork
transitions.

An aggregate is disseminated on the topic of the fork digest of the epoch of
`aggregate.data.slot`.

### Messages

Each message on the topic is about one aggregate, and carries the following:

| Waggle field     | Content                                                                                            |
|------------------|----------------------------------------------------------------------------------------------------|
| `objectID`       | The `AggregateID` of the aggregate, SSZ serialized                                                 |
| `piecesMetadata` | If present, a `ProofChunkMetadata`, SSZ serialized                                                 |
| `pieces`         | If present, a single `AggregatePiece`, SSZ serialized and compressed with Snappy block compression |

```python
class AggregateID(Container):
    slot: Slot
    aggregator_index: ValidatorIndex
    header_root: Root


class ProofChunkMetadata(Container):
    have: Bitvector[TOTAL_PROOF_CHUNKS]
    request: Bitvector[TOTAL_PROOF_CHUNKS]


class AggregatePiece(Container):
    signed_header: List[SignedAggregateHeader, 1]
    chunk: ProofChunk
```

In an `AggregateID`, `slot` is `aggregate.data.slot`, `aggregator_index` is the index of
the aggregator, and `header_root` is the `hash_tree_root` of the `AggregateHeader`.

In a `ProofChunkMetadata`, `have` marks the chunks the sender holds, all of which it
validated, and `request` the chunks the sender asks the receiver to send.

In an `AggregatePiece`, `chunk` is one chunk of the proof, and `signed_header` is either
empty or holds the header of the aggregate. The [Header](#header) section defines when it
is included.

Each `AggregatePiece` is compressed on its own, and the commitment covers the uncompressed
chunks. Let `max_piece_length` be the length of an `AggregatePiece` that holds the largest
`SignedAggregateHeader` and the largest `ProofChunk` their types allow, and
`max_compressed_len` the worst-case length of Snappy compression, as defined for
gossipsub. Nodes MUST NOT send messages on the topic that exceed the following limits, and
MUST treat messages that exceed them as malformed:

- The encoded Waggle message, including its framing, is at most
  `max_compressed_len(max_piece_length) + 1024` bytes long, which leaves room for
  `objectID`, `piecesMetadata` and the framing. Nodes MUST set the maximum message size of
  Waggle for the topic to this limit.
- The uncompressed length in the Snappy header of `pieces` is at most `max_piece_length`.
  Nodes MUST check it before decompressing `pieces`.
- `pieces` is at most `max_compressed_len(n)` bytes long, where `n` is the uncompressed
  length in its Snappy header.

## Aggregate state

A node starts to track an aggregate when it receives the first message about it whose
`AggregateID` passes the checks in [Validation](#validation). It tracks the aggregate
until `MAXIMUM_GOSSIP_CLOCK_DISPARITY` after the end of slot
`slot + MIN_ATTESTATION_INCLUSION_DELAY_PQ`, the slot of the first block that can include
it. This is the aggregate's tracking window; afterwards the node MAY discard its state.

For each tracked aggregate, a node keeps:

- the header, once it received a valid one;
- the valid chunks it holds, verified against the `proof_chunks_root` of the header;
- per peer, the chunks the peer is known to hold: those it announced in `have`, sent to
  the node, or received from the node;
- per peer, whether it is known to hold the header, as described in [Header](#header).

A node only keeps a header that arrived with a valid chunk, and only keeps chunks it
verified against a header. It thus holds the header of an aggregate if and only if it
holds at least one of its chunks.

A node holds the header of at most one aggregate per `slot` and `aggregator_index`, the
first valid one it received. Once it holds one, it stops tracking the other aggregates
with that `slot` and `aggregator_index`. Until then, peers can announce several aggregates
with the same `slot` and `aggregator_index`, of which an honest aggregator signed at most
one. What a node keeps about them MUST be bounded, for example to the latest such
aggregate each peer announced.

An aggregator decides whether and when to broadcast its aggregate as the beacon chain
specifies. To broadcast it, the aggregator computes the chunks of its proof, signs the
`AggregateHeader`, tracks the aggregate with its header and all chunks valid, and
disseminates the chunks as described in [Dissemination](#dissemination).

Once a node holds every chunk of an aggregate, it reconstructs the proof as described in
[Chunking](#chunking), and checks that:

- `compute_proof_chunks_root(proof)` equals the `proof_chunks_root` of the header. Instead
  of recomputing the root, the node MAY check that each chunk has the length that
  `compute_proof_chunks` gives it;
- the proof is valid for the attesters and the attestation data of the aggregate.

If either check fails, the aggregate is invalid. The node does not penalize its peers for
it, SHOULD stop pushing and requesting its chunks, and MAY stop serving them. Otherwise,
the node applies the remaining rules of the beacon chain for accepting an aggregate. If
these make the aggregate invalid, the node handles it in the same way. If they only have
the node ignore it, the node still serves its chunks.

## Validation

There is no gossipsub validation on Waggle topics. Instead, a node checks each message it
receives as follows. _[IGNORE]_ means the node drops the message. _[REJECT]_ means the
node drops the message and SHOULD penalize the sender. Nothing from a dropped message is
used or forwarded, with one exception: a `ProofChunk` that passes the checks on chunks
below MAY be used and forwarded even if the message is dropped for its
`ProofChunkMetadata`, as the inclusion proof makes the chunk valid whoever sent it, and
whatever else the message carries.

Committees and aggregators are read from two states. The checks on a header use the state
of the block being voted for, `aggregate.data.beacon_block_root`. Only the header names
that block, so the check on an `AggregateID` uses the state of the head block instead.
Either state is first advanced to the epoch of the slot if it does not give the committees
of that epoch yet. The two can give different committees when the block being voted for is
on another fork, so a sender is not penalized for the check on an `AggregateID`.

For a message with the `AggregateID` `aggregate_id`:

- _[REJECT]_ The message is well-formed: it is within the size limits above, `objectID`
  deserializes as an `AggregateID`, `piecesMetadata`, if present, deserializes, and
  `pieces`, if present, decompresses and deserializes.
- _[IGNORE]_ `aggregate_id.slot` is not from a future slot (with a
  `MAXIMUM_GOSSIP_CLOCK_DISPARITY` allowance), and the tracking window of the aggregate
  has not ended.
- _[IGNORE]_ The message arrived on the topic of the fork digest of the epoch of
  `aggregate_id.slot`.
- _[IGNORE]_ `aggregate_id.aggregator_index` is an aggregator of one of the committees of
  `aggregate_id.slot`, in the state of the head block.
- _[REJECT]_ No other `AggregateID` with the same `slot` and `aggregator_index` has been
  received from the sender. The node has received such an `AggregateID` when a previous
  message carrying it passed the checks above.
- _[IGNORE]_ The node does not hold the header of another aggregate with the same `slot`
  and `aggregator_index`.

For a message carrying an `AggregatePiece` with the header `signed_header`, if the node
does not hold the header of the aggregate yet, with `aggregate` as
`signed_header.message.aggregate`:

- _[REJECT]_ `hash_tree_root(signed_header.message)` equals `aggregate_id.header_root`.
- _[REJECT]_ `signed_header.message.aggregate.data.slot` equals `aggregate_id.slot`, and
  `signed_header.message.aggregator_index` equals `aggregate_id.aggregator_index`.
- _[REJECT]_ `aggregate.data.index` is `0` or `1`.
- _[REJECT]_ `aggregate.committee_bits` has exactly one bit set, which gives the
  committee.
- _[REJECT]_ `aggregate.data.target.epoch` is the epoch of `aggregate.data.slot`.
- _[IGNORE]_ The block being voted for has been seen. If it has not, the node SHOULD hold
  the `AggregatePiece` instead of dropping it, as described below.
- _[REJECT]_ The block being voted for passes validation.
- _[REJECT]_ The committee exists in `aggregate.data.slot`.
- _[REJECT]_ `aggregate.aggregation_bits` has as many bits as the committee has
  validators, and at least one of them is set.
- _[REJECT]_ The validator `aggregator_index` is an aggregator of the committee.
- _[REJECT]_ `signed_header.signature` is a valid signature of the `AggregateHeader` by
  that validator, as described in [Commitment](#commitment).

If the node already holds the header, it ignores `signed_header` without checking it.

For a message carrying an `AggregatePiece` with the `ProofChunk` `chunk`:

- _[IGNORE]_ The node holds the header of the aggregate, or the message carries one that
  passed the checks above.
- _[REJECT]_ `chunk.index` is less than `TOTAL_PROOF_CHUNKS`.
- _[REJECT]_ The sender has not sent the node a chunk with index `chunk.index` of this
  aggregate before.
- _[REJECT]_ The inclusion proof is valid as verified by
  `verify_proof_chunk_inclusion_proof(chunk, proof_chunks_root)`, with the
  `proof_chunks_root` of that header. A node that already holds the chunk at `chunk.index`
  MAY compare the chunks instead.

A header is kept only if the chunk it arrived with passes these checks.

A node that has not seen the block being voted for cannot finish the checks on the header.
Dropping the `AggregatePiece` would lose its chunk for good as far as that peer is
concerned, as a peer sends a chunk at most once. If the `AggregatePiece` passes the other
checks, those on its chunk included, the node SHOULD therefore hold it until the block
arrives, and then resume the checks, or until the tracking window of the aggregate ends,
and then drop it. It holds at most one `AggregatePiece` per peer and aggregate, and MUST
bound the total size of those it holds. Until the checks pass, it MUST NOT use, announce
or forward the header or the chunk, and SHOULD NOT request other chunks of the aggregate
from that peer. It handles the `piecesMetadata` of the message right away.

For a message carrying the `ProofChunkMetadata` `metadata`:

- _[REJECT]_ `metadata.have` includes every chunk the sender announced in earlier
  `ProofChunkMetadata` about this aggregate. It MAY also include chunks not announced
  before.
- _[REJECT]_ `metadata.request` includes none of the chunks the sender announced in
  `have`, or sent to the node.

A node cannot verify the `have` of a peer, nor the `header_root` of an aggregate whose
header it does not hold. Both only decide which chunks the node pushes to that peer and
requests from it. The peer's `have` also decides whether the node omits an announcement to
a peer that holds all `TOTAL_PROOF_CHUNKS` chunks.

## Header

A node cannot verify a chunk without the header, and no other message brings it. Each node
that sends a chunk therefore decides whether the header goes along, from what it knows
about the peer. A peer is known to hold the header of an aggregate if any of the following
is true:

- The peer announced a `have` about the aggregate that is not empty. A node that holds a
  chunk verified it against the header.
- The peer sent the node a valid chunk of the aggregate.
- The node sent the peer the header before.

A node MUST include the header in every `AggregatePiece` it sends to a peer that is not
known to hold it, and SHOULD NOT include it otherwise. For a given peer and aggregate,
this is the first chunk the node sends, unless the peer showed before that it holds a
chunk.

A node that holds no chunk of an aggregate requests its first chunk with an empty `have`.
Unless the peer sent it the header before, the peer is not known to hold it, and the chunk
it gets brings the header.

A node that receives a chunk without the header while it holds none ignores the chunk, as
described in [Validation](#validation). It gets the header with the first chunk of another
peer.

## Dissemination

The following parameters tune the dissemination. They are not part of consensus, and nodes
MAY use different values, though they SHOULD NOT use a lower `PUSH_PEERS` or
`ANNOUNCE_PEERS`, nor a different `MAX_REQUESTS_PER_PEER`, as it also limits the requests
a peer has to serve.

| Name                       | Recommended value  | Description                                                                                                             |
|----------------------------|--------------------|-------------------------------------------------------------------------------------------------------------------------|
| `PUSH_PEERS`               | `2`                | Number of peers each valid chunk is pushed to                                                                           |
| `PUSH_PHASE`               | `0` milliseconds   | Time after the first chunk of an aggregate arrives during which a node pushes its chunks                                |
| `ANNOUNCE_INTERVAL`        | `50` milliseconds  | Time between rounds of announcements of an aggregate, so that one announcement covers several chunks                    |
| `ANNOUNCE_PEERS`           | `6`                | Maximum number of peers a node announces an aggregate to in each round of announcements                                 |
| `MAX_REQUESTS_PER_PEER`    | `1`                | Maximum number of chunks of an aggregate requested from a peer at a time, beyond which the peer need not serve requests |
| `REQUEST_DELAY`            | `0` milliseconds   | Time after a node starts tracking an aggregate before it requests missing chunks                                        |
| `REQUEST_TIMEOUT`          | `500` milliseconds | Time after which a requested chunk can be requested again, not counting the time to send it                             |
| `REQUEST_TIMEOUT_PER_BYTE` | `16` microseconds  | Time added to `REQUEST_TIMEOUT` for every byte of the chunk                                                             |

> With `PUSH_PHASE` and `REQUEST_DELAY` set to `0`, only the aggregator pushes chunks.
> Every other node announces the chunks it holds and requests those it lacks as soon as it
> learns of them, so the protocol is essentially a segmented announce-and-pull protocol.

A node disseminates the chunks of the aggregates it tracks to the peers that are
subscribed to the topic:

- **Push.** When a chunk becomes valid, the node SHOULD send it right away to `PUSH_PEERS`
  peers that are not known to hold the chunk, preferring those with the fewest pending
  messages. A peer need not have announced the aggregate: the first chunk a peer gets
  brings the header. The node MAY send the chunk to more peers. It MAY limit how many
  chunks of an aggregate it pushes to one peer, so that the chunks spread over its peers.
  `PUSH_PHASE` after the first chunk of an aggregate became valid, the node stops pushing
  its chunks; they are then only announced and served on request. `PUSH_PHASE` does not
  apply to the aggregator.
- **Announce.** The node MUST tell each peer its current `have`, in a `ProofChunkMetadata`
  sent alone or with a chunk or a request, but MAY omit that announcement while the peer
  is known to hold all `TOTAL_PROOF_CHUNKS` chunks, as such a peer has nothing left to
  request or push. A peer that only holds the same chunks as the node still needs the
  announcement, or it may push the node a chunk the node already has. The node announces
  in rounds `ANNOUNCE_INTERVAL` apart, the first at most `ANNOUNCE_INTERVAL` after a chunk
  becomes valid. In each round it sends its current `have` to at most `ANNOUNCE_PEERS`
  peers it has not told it yet; peers it omits do not count toward that number. It SHOULD
  take these peers in turn, starting from a randomly chosen peer for each aggregate, so
  that each peer is told within `ceil(P / ANNOUNCE_PEERS)` rounds, where `P` is the number
  of its peers. Rounds stop once every peer was told the current `have`, and resume when
  it changes. A node that holds no chunk of an aggregate has nothing to announce, and only
  sends `ProofChunkMetadata` about it to request chunks.
- **Request.** The node SHOULD request the chunks it lacks from peers that announced them,
  through `request`, with at most `MAX_REQUESTS_PER_PEER` requests outstanding per peer
  and aggregate. It SHOULD first request the chunks that the fewest of its peers
  announced. A chunk not received within `REQUEST_TIMEOUT`, plus
  `REQUEST_TIMEOUT_PER_BYTE` for every byte of the chunk, SHOULD be requested again, from
  another peer if one announced it. A node SHOULD NOT send requests within `REQUEST_DELAY`
  after it starts tracking the aggregate.
- **Serve.** The node MUST send requested chunks it holds right away, unless it sent them
  to the requester before. It is not required to serve more than `MAX_REQUESTS_PER_PEER`
  requests of a peer about an aggregate at a time: while it has yet to finish sending that
  many requested chunks of the aggregate to a peer, it MAY ignore further requests of that
  peer about it.

To avoid being penalized, a node MUST NOT send a peer a chunk it sent the peer before,
MUST NOT request a chunk from a peer it announced or sent that chunk to, and MUST NOT
remove a chunk from `have` once announced.

A node MAY stop requesting the chunks of an aggregate once it accepted an aggregate with
the same attestation data and committee whose attesters include all attesters of the
former, as it would then ignore the former once complete. It still serves the chunks it
holds.

## Security considerations

Chunks are not signed individually: their authenticity derives from the aggregator's
signature via `proof_chunks_root`. A node only forwards chunks it verified against a
header signed by an aggregator of the committee, so chunk spam is filtered at the first
hop.

Valid chunks do not imply a valid proof. On gossipsub, an invalid proof stopped at the
first hop. Here chunks are forwarded before the proof can be verified, so each aggregator
can make the network disseminate one invalid proof, of up to the maximum size, per slot it
is selected for. The aggregator is not penalized for it.

A faulty aggregator can sign two different headers for the same slot. Their object IDs
differ, so their chunks do not mix, but nodes that track different ones cannot complete
them from each other, and none of them may reach every node. The aggregates of the other
aggregators of the committee are not affected.

Before a node holds a header, it cannot verify the `header_root` a peer announces. A
malicious peer can thus announce an aggregate that does not exist, under the index of an
eligible aggregator. This costs the node one request and the state it keeps about that
aggregate, which is bounded. If the peer serves a chunk with an invalid header, the node
penalizes it.

A node holds an `AggregatePiece` whose block it has not seen before it can verify the
signature, so a malicious peer can fill that space with made-up headers, once per eligible
aggregator and slot. This is why nodes bound the total.

Leaving out the header relies on the stream delivering messages in order.

Two distinct chunks that both verify at the same index against the same
`proof_chunks_root` would imply a hash collision, so at most one chunk per index can
propagate for a given aggregate. This requires the bound on `chunk.index`:
`is_valid_merkle_branch` reads only the low `PROOF_CHUNK_INCLUSION_PROOF_DEPTH` bits, so
without it the same chunk could propagate again at `index + k * TOTAL_PROOF_CHUNKS`.

Waggle does not interpret requests, so it cannot bound them. As a node sends a peer each
chunk at most once, a peer can make it upload at most one copy of each aggregate.

## Open questions

- A peer can get the header of an aggregate from several nodes, as each of them pushes it
  a first chunk before the announcement of the peer reaches them. Announcing the first
  chunk without delay, or pushing to fewer peers, may lower this.
- The networking scheme could be extended by erasure coding the chunks, so that a receiver
  can reconstruct the proof from a subset of chunks. Waggle does not require pieces to be
  slices of the object, so it can carry erasure-coded chunks as well.
- The same scheme applies to other leanVM proofs that are broadcast with a signature of
  their producer, for example proofs that merge the proofs of several committees.
- A peer that restarts with the same peer ID loses its chunks, but the nodes that sent
  them to it before may not send them again, and it is penalized if it announces fewer
  chunks than before. Resetting what is kept per peer when it reconnects would solve this,
  along with a limit on how often it can do so.
