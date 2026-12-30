---
status: experimental
---

# Gossipsub-Plus: recommended request and gossip scheduling

A gossipsub router that follows these recommendations remembers which peers announced a
message that it still needs. It requests the message from one of them at a time. It
spreads its gossip over the heartbeat, and when it publishes a message, its pushes
normally go out before its gossip.

The recommendations change how a router keeps announcements, when it sends its requests
and its gossip, and how long it keeps its own messages in the cache. They add no message,
field or protocol ID to gossipsub v1.0 to v1.2, so a router can adopt them without its
peers. Eager push to the mesh is unchanged, because the goal is an easy, local change.

## Problem

Some routers request a message from every peer that announces it, and can receive several
full copies ([go-libp2p-pubsub
issue #606](https://github.com/libp2p/go-libp2p-pubsub/issues/606)). Others ask only one
or two peers but forget the other announcements, so after a failed request they wait for a
new `IHAVE`. Routers also send their gossip in one burst at the heartbeat. The `IWANT`s
then return together, and the answers queue on one uplink.

## Requesting from one announcer at a time

An *offer* is a stored announcement: one peer has announced one message ID.

**Storing offers.** The router applies its existing checks to an `IHAVE`, including the
score and flood checks of
[v1.1](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.1.md#spam-protection-measures).
It then SHOULD store an offer for each ID that passes them and that it has not seen. A
peer has at most one offer per ID, and a new announcement renews it. The router MUST bound
the offers it stores per peer, and MUST drop a peer's offers when the peer disconnects. It
MUST drop an offer at the latest `OfferTTL` after the peer last announced the ID. It
SHOULD drop the offer earlier if it expects that the peer no longer has the message in its
cache.

**Requesting.** The router sends an `IWANT` for an ID to one peer that offered it. For the
length of the *request window* `W`, counted from when it sends the request, it MUST NOT
request the ID again, unless the asked peer disconnects. A renewed offer does not restart
the window. If the message has not arrived after `W`, the router SHOULD request it again
from a stored offer, without waiting for a new `IHAVE`. The first answer may still be on
its way, so a second copy remains possible.

While a request waits in the router's own send queue, the router MUST NOT queue another
one for the same ID. If it drops the request before sending it, no window has started, and
it turns to the stored offers again.

**Which peer.** Among the offers that pass the checks below, the router SHOULD prefer
peers in this order:

1. peers to which it has not sent an `IDONTWANT` for the ID, because the others may refuse
   to answer;
2. among these, peers that are not [parked](#peers-that-do-not-deliver);
3. among these, peers that it has not asked for the ID yet, and then the one that it asked
   longest ago.

Among equal peers the choice is up to the router. It SHOULD NOT follow an order that all
routers share, such as the lowest peer ID or a hash of the message ID and the peer ID,
because many routers then send their requests for a message to the same few peers.

A router SHOULD NOT request an ID from the same peer more often than the peer is likely to
answer. Most implementations answer three requests for an ID from one peer, and at least
one answers a single request for each announcement. If no offer is left to use, the router
waits for the next `IHAVE`.

**Before each request**, the router checks again that the peer is connected, passes the
score threshold and is within the request limits. If a limit stops the request, the router
tries another peer's offer. The offer stays stored, and the router can use it when the
limit resets. The router SHOULD send all requests that are due to one peer in one RPC,
because some implementations limit the number of RPCs with an `IWANT` that they answer per
heartbeat.

**Arrival.** When a copy arrives from any peer, the router stops requesting the message.
It drops the offers for its ID once validation has accepted, rejected or ignored the
message. If the router loses the copy before that, for example because its validation
queue is full, it keeps the offers and SHOULD request the message again when no request
window is running for it. A router that marks messages as seen before it validates them
has to let the next copy in. Peers to which the router has sent an `IDONTWANT` may refuse
the request until that has expired.

The rule assumes that the ID is derived from the content, as on Ethereum, so that every
copy is the same message. With other IDs, a rejected copy says nothing about the next one,
and the router keeps the other offers.

### Peers that do not deliver

When a peer has answered nothing during the request window `W` after a request to it, the
router MAY prefer other peers' offers until the peer answers again. This is called
*parking* the peer. If only parked peers offer a message, the router SHOULD still request
it from one of them. Parking MUST NOT change the peer's score or its place in the mesh,
because slow but honest peers can be parked too. The promise tracking of v1.1 (`P₇`) is
separate and keeps its own follow-up time.

## Choosing the request window

`W` SHOULD cover the time that the asked peer needs to deliver the message: a round trip,
the wait in the peer's send queue and the transmission. On a loaded network the wait in
the queue can be the longest of the three, even for a small message. If `W` is too short,
the router requests a second copy while the first is on its way. If it is too long, a lost
answer costs more time.

**Fixed window.** A router SHOULD start with a constant that fits the traffic and the
links it expects. An `IHAVE` does not tell the size of a message, so the constant has to
fit the largest messages. Two examples from our simulations, each only for the load it
names:

- **`800 ms` where plain gossipsub fills the home downlinks (50 Mbps)** and messages have
  up to 1 MiB. In the PQ-Orbit slot with `200 ms`, routers requested a second copy of many
  large messages. The 50/25 Mbps nodes that receive pushes received 38.0 MB per slot, and
  99 % of them had the payload 5.70 s after its release. With `800 ms` it was 25.0 MB and
  3.65 s. On a 25 Mbps uplink, sending 1 MiB takes 336 ms without any wait. The longer
  window costs time where a node depends on requests: the time by which 99 % of the 500
  Mbps nodes that receive no pushes had the block was 0.45 s longer than with `200 ms`,
  and 0.95 s longer when one node in ten never answered.
- **`200 ms` where home downlinks have room** and messages have up to 200 KB. With one
  node in ten never answering, the time by which 99 % of the 500 Mbps nodes that receive
  no pushes had the block was 0.91 s shorter than with `800 ms`, and the payload's 0.64 s.
  For the other nodes these times stayed within 0.02 s, and no difference in traffic
  showed. As long as every peer answered, no difference in time showed for any of these
  nodes.

If a router cannot tell which load it will meet, the longer window is the safer one. Where
it was too long, at today's sizes, it cost only nodes that receive no pushes, up to 0.9 s,
and only when some peers never answered. Where `200 ms` was too short, in the PQ-Orbit
slot, the median 50/25 Mbps node received 13 MB more per slot, and the time by which 99 %
of these nodes had the payload was 2 s longer.

**Measured window.** A router MAY instead measure how long its peers take to answer, and
use a high quantile of these response times as `W`, between a floor and a ceiling. It can
keep one `W` for all its peers, or one for each peer once it has enough samples from that
peer. Both choices follow this specification: the window is local to the router, and its
peers do not need to know it. Measuring saves choosing a constant for each load, but a
router then needs some time to learn. In the first of twelve PQ-Orbit slots, with every
peer answering, the median 50/25 Mbps node that receives pushes received 5 MB more than
with `800 ms`.

In our simulations of the PQ-Orbit slot, with 55 ms of latency one way on average, the
50/25 Mbps nodes that receive pushes did no worse with `800 ms` than with a measured
window, within 1 MB per slot and 0.25 s. For the 500 Mbps nodes that receive no pushes,
the time by which 99 % had the block or the payload was 0.26 to 0.50 s shorter on average
with the measured window, with and without silent peers. For three of these four times the
gain showed, but six seeds do not settle whether it is more than 0.25 s. With many large
votes, fewer votes arrived with the measured window: at the end of the slot, the 50/25
Mbps nodes that receive pushes had 95.7 % of the votes in the aggregates, against 98.2 %
with `800 ms`. The median 50/25 Mbps node received 2.9 MB less there. A measured window
takes more work to implement:

- A response time runs from the oldest open request to a peer for an ID to the first copy
  of it that arrives from that peer. That closes the measurement.
- A copy that arrives after `W`, or after another peer's copy, counts too. Without these
  late copies the estimate is too low, and the router keeps asking too early.
- An unanswered request gives no sample.
- The router has to bound the records it keeps for this.

The router we simulated uses the 0.8 quantile, a floor of 200 ms and a ceiling of 3 s. It
keeps one `W` for each peer, and uses one over all its peers until a peer has given eight
samples. Before the first sample from any peer it uses 200 ms. It keeps no list of
response times: each slower one raises the estimate by 8 %, and each faster one lowers it
by 2 %. So the estimate follows a change slowly.

## Pacing gossip

The router SHOULD spread its gossip over the time until the next heartbeat, for example
over 16 equal steps, instead of sending it all at once. It MAY choose the peers and
message IDs at the heartbeat or when it sends. It still gossips to as many peers per topic
and heartbeat as gossipsub asks for. It SHOULD send all the gossip for one peer in the
same step, because receivers limit the number of `IHAVE` messages per heartbeat. An
`IHAVE` SHOULD name only IDs that are still in the message cache.

**The router's own messages.** A router SHOULD leave a message that it publishes itself
out of its gossip at first. At each heartbeat it checks whether one of these is true. If
so, the message takes part in the gossip from this heartbeat on:

- No push of the message is left to write. Answers to `IWANT`s do not count as pushes.
- A peer has sent the router an `IHAVE` or an `IDONTWANT` for the message.
- The router has already left the message out at `OwnGossipWait` heartbeats.

From then on the message takes part in the gossip for `mcache_gossip` heartbeats, as
usual. The router keeps it in its cache during the wait and for `mcache_len` heartbeats
after it, and answers requests for it all that time, within its usual limits. The reason
for the wait is that at first the publisher is the only node that can answer an `IWANT`,
and its answers share the uplink with its pushes. An `IHAVE` or `IDONTWANT` from a peer
suggests that another node has received the message. That node may still be validating it,
and the signal can be false.

The wait matters most for a publisher with a slow uplink. In simulations of the PQ-Orbit
slot where a 50/25 Mbps node proposed the block, 99 % of the nodes that receive pushes had
it after 3.82 s with the wait and after 8.00 s without it. With a 10 Gbps proposer, no
difference in time showed over all these nodes, but the proposer sent fewer answers. For
the 50/25 Mbps nodes alone, six networks did not settle it. A router that follows the
other rules should not leave this one out. With a 50/25 Mbps proposer, 41 % of the votes
were cast for its block with plain gossipsub, 98 % with Gossipsub-Plus, and 5 % with
Gossipsub-Plus without the wait.

## Parameters

| Parameter | Description | Starting value |
|---|---|---|
| `W` | Time before the router requests an ID again | a constant that fits the load, such as `800 ms` or `200 ms` (see above), or measured |
| `OfferTTL` | Longest time an offer is kept | `30 seconds` in our simulations; less where peers drop messages sooner. With six heartbeats of 700 ms, a peer keeps a message for 3.5 to 4.2 s |
| `MaxOffersPerPeer` | Offers stored per peer | a few times the messages expected in `OfferTTL`, at least `256` |
| `OwnGossipWait` | Most heartbeats at which a router leaves its own message out | `10`, with heartbeats of 700 ms |

## Security considerations

- **Withholding.** A peer that announces a message and does not deliver it delays the
  request by up to `W`. Several such peers, asked one after another, can delay the message
  past its deadline. Parking limits how often one peer can do this, but a peer that
  answers just in time is never parked. A peer that announces early is asked early. In
  go-libp2p-pubsub, `P₇` does not count such a peer's failure if any other peer delivers
  the message in time. The silent peers in our simulations did not try to be the first.
- **False announcements.** Made-up IDs fill only the sender's own share of offers, but
  each can still cost the router a few requests. The number of peers bounds the offers for
  one ID. If a router sets a smaller bound per ID, colluding peers can fill it.
- **Penalties for honest peers.** A request for a message that has left the peer's cache
  stays unanswered. With `P₇` that can cost an honest peer score. Dropping old offers
  early and limiting repeated requests make this less likely.

## Simulation results

We simulated 1,000 nodes with links from 50/25 Mbps to 10 Gbps (down/up) and the messages
of a slot. All nodes run the same router. One node in ten receives no pushes and depends
on gossip. There are three settings:

- **The PQ-Orbit slot** ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)): a block of
  587 KB, a payload of 1 MiB, 128 columns and 256 votes of 2.4 KB. With plain gossipsub it
  fills the 50 Mbps downlink of a home node. A 10 Gbps node proposes the block.
- **Many large votes:** the slot after the Gloas fork with post-quantum signatures, a
  block of 274 KB and aggregates of 266 KB. It nearly fills that downlink with either
  router.
- **Today's sizes:** the slot after the Gloas fork, with room on the home downlinks. In
  this setting and in the one before, a 50/25 Mbps node proposes the block.

The figures are means over six seeds, and each run counts the last three of its four
slots. The payload's times run from its release. In the PQ-Orbit slot, the times are those
of the 50/25 Mbps nodes that receive pushes, over the three slots together, and the median
node is one of these. In the other two settings the times are those of all nodes that
receive pushes, in the slowest of the three slots, and the median is over all 50/25 Mbps
nodes. For the 500 Mbps nodes that receive no pushes, the other two settings have the mean
of the three slots.

| | Plain gossipsub | Gossipsub-Plus |
|---|---|---|
| **The PQ-Orbit slot, `W` = 800 ms** | | |
| 99 % of the 50/25 Mbps nodes have the block after | 6.55 s | 2.73 s |
| 99 % of the 50/25 Mbps nodes have the payload after | 10.51 s | 3.65 s |
| Received by the median 50/25 Mbps node per slot | 74.6 MB | 25.0 MB |
| 99 % of the 500 Mbps nodes that receive no pushes have the payload after | 1.27 s | 2.38 s |
| **Many large votes, `W` = 800 ms** | | |
| 99 % of the nodes have the block after | 7.63 s | 3.16 s |
| 99 % of the nodes have the payload after | not within 11 s | 4.59 s |
| Received by the median 50/25 Mbps node per slot | 75.0 MB | 68.4 MB |
| 99 % of the 500 Mbps nodes that receive no pushes have the payload after | 1.14 s | 2.26 s |
| **Today's sizes, `W` = 800 ms** | | |
| 99 % of the nodes have the payload after | 0.97 s | 0.78 s |
| Received by the median 50/25 Mbps node per slot | 16.6 MB | 13.3 MB |
| 99 % of the 500 Mbps nodes that receive no pushes have the payload after | 0.82 s | 1.37 s |

- **The gain is largest where plain gossipsub fills the home downlinks.** Where they have
  room, the rules mostly save traffic.
- **The saving in traffic holds with other queues and with routers that forward later. The
  gain in time depends on both.** In these runs connections share each link equally, and
  routers forward blocks and payloads at once. We changed one or both on three seeds of
  the PQ-Orbit slot. The median 50/25 Mbps node then received 66 to 74 % less than with
  plain gossipsub, against 67 % here. With one queue per link, 58 % of these nodes had the
  block by 3 s with plain gossipsub, in place of 9 %, and all had it with Gossipsub-Plus.
  With one queue and a long wait before routers forward (0.9 s on average, a high
  estimate), only 57 % had it with either. That time includes the receiving router's own
  wait.
- **The cost falls on well-connected nodes that receive no pushes.** They ask one peer at
  a time and wait longer than a node that asks every peer at once.
- **A router can follow these rules alone.** We ran networks where one node in ten
  followed them, with `W` = 200 ms, and the others ran plain gossipsub. We compared the
  50/25 Mbps nodes that receive pushes: nine that followed the rules and 81 others.
  Counted in whole messages, the median of the nine received 41 to 43 % less in the
  PQ-Orbit slot, and 14 to 21 % less at today's sizes, with and without silent peers.
  These are two groups of nodes in one network, not one router before and after a change.
  No delay of the block or the payload showed for the nine. Of the nodes that receive no
  pushes, those that followed the rules had the block 0.03 to 0.05 s and the payload 0.10
  to 0.12 s later on average at today's sizes. In the PQ-Orbit slot they had the payload
  0.5 to 0.6 s sooner. We did not simulate such a mixed network with `W` = 800 ms.

The simulated router differs from the text above. It can ask the same peer again without a
limit. It does not request a message again that it has lost before validation. It starts a
request window before it knows whether its send queue took the request. It sends each
repeated request in an RPC of its own. It removes old offers at its heartbeat, so it can
use one for up to a heartbeat after `OfferTTL`. Its parking timer is 1 ms in these runs,
so it has next to no effect. Among peers that it has not asked yet, it prefers those that
have not failed since their last answer.

A publisher on a thin uplink can still be slow when it owes other nodes the answers to
many requests. These recommendations do not cover that case.

[Gossipsub-Plus and Gossipsub-PushPull in
simulation](https://notes.ethereum.org/@cskiraly/gossipsub-plus-pushpull) has the setup
and the other results.

## Prior work

- Requesting from one announcer at a time and parking peers that do not deliver build on
  [*Informed
  Diffusion*](https://ethresear.ch/t/informed-diffusion-making-home-builders-publish-fast/26151).
  That post builds on issue #606, on the limit per message and heartbeat in
  [go-libp2p-pubsub #625](https://github.com/libp2p/go-libp2p-pubsub/pull/625) by Marco
  Munizaga, on the one-request window of das-simulator-nim, and on [*What segmented
  payload diffusion is made
  of*](https://ethresear.ch/t/eip-8411-what-segmented-payload-diffusion-is-made-of/26025).
- [go-libp2p-pubsub #730](https://github.com/libp2p/go-libp2p-pubsub/pull/730) tracks the
  outstanding requests for each message. In its review, sukunrt [asked for announcements
  to be
  stored](https://github.com/libp2p/go-libp2p-pubsub/pull/730#issuecomment-5509825145), so
  that a new `IWANT` can go out when one expires.
  [#731](https://github.com/libp2p/go-libp2p-pubsub/pull/731) drafts the measured window.
- Two implementations already limit parallel requests. With peer scoring on, rust-libp2p
  requests an ID from one peer and by default from no other for 3 s. Nim-libp2p requests
  it from two peers at most by default. Neither stores the other announcements, so after a
  failed request both wait for a new `IHAVE`.
