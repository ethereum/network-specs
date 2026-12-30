---
status: experimental
---

# Gossipsub-PushPull: push a message to a few peers, announce it to the rest

Gossipsub-PushPull changes how a router forwards messages on the topics that a network
chooses. The router pushes such a message to a few of its mesh peers and announces it to
the others at once. Those peers request it if they still need it. The router pushes less
as more of its mesh peers are known to have the message. A router still pushes the
messages that it publishes itself to its whole mesh.

The rules build on [Gossipsub-Plus](gossipsub-plus.md), which changes how a router
requests messages and when it sends gossip, and which leaves eager push unchanged. A
single router can adopt Gossipsub-Plus. The rules of this specification apply only towards
peers that take announcements in place of pushes. A network can switch them on for all its
nodes together. Or its routers [say that they take
announcements](#routers-that-say-that-they-take-announcements), and each of them can start
to forward by these rules at any time. The announcement is gossipsub's `IHAVE` and the
request is its `IWANT`. Only a router that says what it takes needs a new field, in the
first message that gossipsub v1.3 sends. The rules need `IDONTWANT`, from [gossipsub
v1.2](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.2.md).

## Problem

A gossipsub router pushes each new message to every mesh peer that has not sent an
`IDONTWANT` for it. Several peers can push the same message to a node in parallel, before
its `IDONTWANT` reaches them. Gossipsub-Plus reduces the duplicates that come from
requests, but not these.

## Which messages

Push-pull saves copies and adds a request for some receivers. On busy links, the copies it
saves can shorten the queues enough to make delivery faster. On links with room, the extra
request can make delivery slower.

So a network SHOULD choose the topics for which it switches push-pull on, and a minimum
message size if that is useful. The choice depends on the traffic, the links and the
deadlines. The network MUST make sure that the nodes that follow these rules send
`IDONTWANT` for the messages it chooses, because otherwise a router does not learn which
peers have them. A minimum size applies to the length of the message's `data` field.
Routers forward all other messages as gossipsub does.

What our [simulations](#simulation-results) showed for three loads, always with `W` = 800
ms:

- **The PQ-Orbit slot,** with a block of 587 KB, a payload of 1 MiB and votes of 2.4 KB.
  With a 10 Gbps node as the proposer and push-pull for every message, every kind of node
  received less than with Gossipsub-Plus: the 50/25 Mbps nodes a fifth, and the 500 Mbps
  nodes less than a third. The 50/25 Mbps nodes also had the block and the payload sooner,
  and all faster nodes had them later. With [other queues or later
  forwarding](#simulation-results), the 50/25 Mbps nodes no longer had the block sooner on
  average, and with long waits not the payload either. 99 % of the 500 Mbps nodes had the
  block after 2.04 s in place of 0.70 s. So a network that accepts this delay SHOULD
  switch push-pull on for every message. With push-pull for the block and the payload
  only, more traffic remained, and the time by which 99 % of the nodes had the block was
  longer for every kind of node. When a 50/25 Mbps node proposed the block, push-pull for
  every message cost votes. Of the slot's 256 votes, the 50/25 Mbps nodes had 93.7 % for
  that block by 5 s, and 98.6 % with Gossipsub-Plus. Almost all the others were for an
  older block, because more voters did not have the new one at 3 s. 99 % of the 10 Gbps
  nodes, which cast most of the votes, had it after 3.26 s in place of 2.10 s. With plain
  gossipsub, the 50/25 Mbps nodes had 1.1 % of the votes for that block by 5 s, on other
  seeds: 41 % of the votes were for that block, but most of them came later, because plain
  gossipsub fills the downlinks of these nodes.
- **Many large votes,** a slot after the Gloas fork with post-quantum signatures.
  Push-pull for the block and the payload saved traffic, and 90 % of the 50/25 Mbps nodes
  had the payload sooner. For 99 % of them, six seeds do not settle it. With push-pull for
  every message, they received 12.9 MB per slot in place of 59.2 MB, and had the payload
  sooner still. The faster nodes had it later: 99 % of the 500 Mbps nodes after 1.95 s in
  place of 0.84 s. For the block, six seeds do not settle whether it comes sooner or later
  than with push-pull for the block and the payload only, so this text makes no
  recommendation between the two.
- **Today's sizes.** Push-pull for the block and the payload saved a tenth of the traffic,
  but the block arrived 0.25 s later and the payload 0.52 s later. With push-pull for
  every message, the 50/25 Mbps nodes received half of the traffic, 6.6 MB per slot in
  place of 13.3 MB. The delay stayed: the block arrived 0.25 s and the payload 0.51 s
  later than with Gossipsub-Plus. So a network that accepts this delay SHOULD switch
  push-pull on for every message.

## Which peers

A peer may ignore an announcement, or request the message from each peer that announces it
and receive several copies. So a router SHOULD use push-pull only towards mesh peers that
it expects to take announcements: they follow the request rules of Gossipsub-Plus and
[read enough announcements](#the-announcement-limit). It pushes to all other mesh peers as
gossipsub does, including those that speak only gossipsub v1.1. A network can create this
expectation by switching the rules on for all its nodes together, for example at a fork.
Or its [routers say it](#routers-that-say-that-they-take-announcements).

## Forwarding

A router does the following when it first accepts a message that it did not publish,
whether the message came as a push or as an answer to a request. *Mesh peers* are the
peers in its mesh for the message's topic at that moment.

1. It counts the *holders*: the mesh peers from which it has an `IDONTWANT` for the
   message that it accepted and that has not expired. The peer that delivered the message
   and the message's author count only if they have sent one too.
2. It takes the holders out of its list of mesh peers, and also the peer that delivered
   the message and the message's author, if the message names one. It makes gossipsub's
   usual checks for the peers that are left.
3. It pushes the message to the peers on the list towards which it does not use push-pull.
4. From the other peers on the list it chooses `max(0, R - holders)`, or all of them if
   there are fewer, and pushes the message to them. How it chooses is up to the router,
   but its choice SHOULD be independent of other routers' choices. If all routers ranked
   the peers alike, for example by a hash of the message ID and the peer ID, they would
   push to the same ones.
5. It announces the message to the rest of the list at once, with an `IHAVE`. If a peer
   may ignore the `IHAVE` because of its [announcement limit](#the-announcement-limit),
   the router SHOULD push the message to that peer instead.

`R` limits only the pushes of step 4. Those of step 5 always come on top of it. Those of
step 3 do too, except where [routers say that they take
announcements](#routers-that-say-that-they-take-announcements). If the router accepts an
`IDONTWANT` from a chosen peer before it queues that peer's copy, it skips the peer and
does not choose another one.

A router does this once for each message. A second copy does not start it again, and
neither does a peer that joins the mesh later.

**Answering.** The router keeps the message in its cache as usual, and it MUST record the
immediate `IHAVE` like one that it sends as gossip. This matters for implementations that
answer only for IDs that they have announced to the asking peer. The usual checks and
limits apply to its answers.

**What stays as it is.** The immediate `IHAVE` does not replace the gossip at the
heartbeat, which follows Gossipsub-Plus. Explicit peers, peers that speak floodsub, and
fanout are handled as in gossipsub. So is a router's own message: the router pushes it to
its whole mesh, or to more peers if it uses flood publishing, because at first no other
node has it. If it pushed to two peers and those copies were slow, the announcement would
bring it requests for more copies, which share its uplink with the pushes.

## Routers that say that they take announcements

A router MAY say, in the `Extensions` control message of [gossipsub
v1.3](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.3.md),
that it takes announcements in place of pushes. This needs one new field in that message.
The field and its number remain to be specified in libp2p/specs.

**What it promises.** A router that says so tells its peers how it receives, on all
topics:

- It MUST process an immediate `IHAVE` from a mesh peer as it processes gossip.
- It MUST follow the request rules of Gossipsub-Plus for all messages.
- Its `MaxIHaveMessages` MUST be at least 512, and it MUST count as described under
  [Receiving](#the-announcement-limit). A sender assumes 512 unless it knows a higher
  limit. The other limits on IDs and requests still apply.

It says nothing about how the router forwards. A router can say it and still push every
message to its whole mesh.

What a peer has said holds as long as the gossipsub stream on which it said it. A peer
whose first message has not arrived yet, or does not have the field, counts as one that
has not said it.

**Forwarding.** If a network has not switched push-pull on for all its nodes together, a
router that uses it MUST change two steps. It does so even if it does not say itself that
it takes announcements, and if none of its peers does:

- In step 3 it pushes the message to every peer on the list that has not said that it
  takes announcements.
- In step 4 it chooses `max(0, R - holders - pushes of step 3)` of the other peers, or all
  of them if there are fewer.

The rest stays as it is: step 5 with its pushes because of the announcement limit, the
rule on a later `IDONTWANT`, and the router's own messages, which it pushes to its whole
mesh.

**Who says it.** What a router says is about its own connection. A router MAY say it when
saving traffic matters more to it than the time that a request takes. In our simulations
of the PQ-Orbit slot, the 50/25 Mbps nodes saved both traffic and time by it. The nodes
with 500 Mbps and more did not say it, and had the messages sooner than when they did. The
nodes in between saved traffic and lost time. A router that takes announcements depends on
its requests, so the risks named under [Withholding](#security-considerations) matter most
to it.

The proposed [Choke extension](https://github.com/libp2p/specs/pull/681) also lets a node
ask a mesh peer for announcements, separately for each topic. It does not fix the request
rules and the announcement limit that a sender has to know, so using it here would need an
agreement on those.

**What we simulated.** In the PQ-Orbit slot with push-pull for every message and `W` = 800
ms, 10, 50, 90 or 100 % of the routers forwarded by these rules, and the others followed
Gossipsub-Plus alone. All routers with less than 500 Mbps said that they take
announcements, and the faster ones did not. Each figure is the mean of twelve networks,
over the nodes that receive pushes.

| Routers that forward by these rules | 0 % | 10 % | 50 % | 90 % | 100 % |
|---|---|---|---|---|---|
| Received by the median 50/25 Mbps node per slot | 25.0 MB | 22.8 MB | 13.2 MB | 5.5 MB | 3.8 MB |
| 99 % of the 50/25 Mbps nodes have the block after | 2.74 s | 2.58 s | 1.91 s | 1.99 s | 2.11 s |
| 99 % of the 50/25 Mbps nodes have the payload after | 3.60 s | 3.34 s | 2.26 s | 2.24 s | 2.46 s |
| 99 % of the 100/50 Mbps nodes have the block after | 1.17 s | 1.04 s | 1.11 s | 1.79 s | 1.87 s |
| 99 % of the 100/50 Mbps nodes have the payload after | 1.36 s | 1.35 s | 1.47 s | 2.08 s | 2.36 s |
| 99 % of the 200/100 Mbps nodes have the block after | 0.79 s | 0.79 s | 1.00 s | 1.60 s | 1.76 s |
| 99 % of the 200/100 Mbps nodes have the payload after | 1.00 s | 1.03 s | 1.38 s | 1.92 s | 2.29 s |
| 99 % of the 10 Gbps nodes have the block after | 0.67 s | 0.68 s | 0.65 s | 0.63 s | 0.66 s |
| 99 % of the 10 Gbps nodes have the payload after | 0.88 s | 0.91 s | 0.97 s | 0.88 s | 1.02 s |

- The 50/25 Mbps nodes gained with either way of forwarding. At 50 %, those that followed
  Gossipsub-Plus alone received 13.2 MB, and those that forwarded by these rules 13.3 MB.
- The nodes in between received less, and later. At 90 %, the median 200/100 Mbps node
  received 11 MB less than with Gossipsub-Plus, and the median 100/50 Mbps node 14 MB
  less.
- For the nodes with 500 Mbps and more, the mean delay of block and payload together
  changed by 0.01 s at most up to 90 %. At 50 %, 99 % of them had the payload 0.08 to 0.09
  s later. At 100 % it was 0.13 s for the 500 Mbps nodes (−0.16 to 0.42 s) and 0.14 s for
  the 10 Gbps nodes (−0.14 to 0.42 s). Twelve networks do not settle whether that is
  within 0.25 s.
- When a 50/25 Mbps node proposed the block, the 50/25 Mbps nodes had 98.1 to 98.4 % of
  the votes for it by 5 s at 50, 90 and 100 %. With Gossipsub-Plus alone it was 95.6 %, or
  98.4 % without one network in which a slot started slowly. Twelve networks do not settle
  whether these routers cost a home proposer more than 1 point. At 100 %, 99 % of the 10
  Gbps nodes had that block 0.07 s later than with Gossipsub-Plus (−0.27 to 0.41 s), and
  0.21 s later without that network (0.02 to 0.39 s).
- With one node in ten silent, the 50/25 Mbps nodes had at least 99.9 % of the votes by 5
  s, and 99 % of the nodes with 500 Mbps and more had block and payload at most 0.06 s
  later than with Gossipsub-Plus. The nodes in between lost more than above: at 90 %, 99 %
  of the 200/100 Mbps nodes had the block 1.25 s later and the payload 1.38 s later. For
  the 100/50 Mbps nodes it was 1.04 and 1.06 s.

Two other ways did worse. In the first, only the routers that forward by these rules said
that they take announcements, and the pushes of step 3 came on top of `R`. The 50/25 Mbps
nodes with Gossipsub-Plus alone then saved nothing, and at 90 % the nodes with 500 Mbps
and more had the messages 0.16 to 0.30 s later on average. In the second, all routers said
it, and these nodes had the messages 0.36 to 0.37 s later.

The routers said it when they connected, before the first slot. We have not simulated
networks where only some of the slower routers with Gossipsub-Plus can say it, or a router
that says it and does not keep to it.

## The announcement limit

A gossipsub router ignores further `IHAVE`s from a peer that has sent it too many since
its last heartbeat. The limit is `MaxIHaveMessages`, by default 10. Implementations count
differently. go-libp2p-pubsub, for example, counts every RPC with a control message,
`IDONTWANT`s included. A mesh peer that ignores the `IHAVE` does not learn that this
router has the message, and the gossip at the heartbeat does not tell it either, because
it goes only to peers outside the mesh.

- **Receiving.** A router MUST count each RPC that contains an `IHAVE` once, whatever the
  number of its topics and IDs, and MUST NOT count other RPCs towards this limit. The
  count starts again at each heartbeat of the receiver. The limits on the number of IDs
  still apply.
- **Sending.** Before it queues an immediate `IHAVE`, a router estimates the peer's count
  over the last heartbeat interval. It counts each RPC once, over all topics, with the
  ordinary gossip and with the RPCs that still wait in its queue for the peer. It counts
  as the peer does: towards a peer that follows these rules, only the RPCs that contain an
  `IHAVE`. If it does not know how the peer counts, it SHOULD count every RPC with a
  control message. If it does not know the peer's limit, it SHOULD assume 10. Once the
  count has reached the limit, the peer may ignore one more `IHAVE`.

The sender's count is an estimate, because the heartbeats of the two routers are not
aligned and RPCs wait in queues.

**Bursts of small messages need a higher limit.** If a network switches push-pull on for
them, for example for votes, it SHOULD raise `MaxIHaveMessages` on all its nodes. With a
limit of 10, the announcements of a burst soon use it up, and the routers push the rest.
In our simulations of the PQ-Orbit slot with push-pull for every message, a 50/25 Mbps
node received 2.9 MB of votes per slot with a limit of 10, and 0.7 MB with 512. We tested
no value in between. In that slot no router reached 512. In the two other loads routers
did, and pushed the rest, so a higher limit might save more there. We did not test one.

## Requesting

A router MUST follow the request rules of Gossipsub-Plus for all messages, also for those
that it would forward by eager push, because an `IHAVE` does not tell the size. If it
requested a large message from every peer that announces it, the answers would bring back
the copies that the smaller push saved.

An immediate `IHAVE` and one sent at the heartbeat are the same to the receiver and pass
the same checks. If the receiver still needs the message, each becomes an offer. If a peer
announces a message again, that renews its offer and does not restart the request window.

With push-pull more nodes depend on a request, so the request window `W` matters more. It
has to cover the wait in the asked peer's queue and the transmission of the whole message.
If it is too short, nodes repeat their requests while the answers are still queued, and
the extra answers delay the next messages. A router SHOULD start with the fixed window
that Gossipsub-Plus gives for its load. In the PQ-Orbit slot that is `800 ms`, and the
reason is traffic: there, with push-pull for every message, a 50/25 Mbps node received 4.8
MB per slot with 800 ms and 7.0 MB with the measured window. In runs of twelve slots with
every peer answering, the difference was still 1.9 MB per slot in slots 9 to 12. The times
by which 99 % of these nodes, and of the 500 Mbps nodes that receive no pushes, had the
block and the payload were 0.28 to 0.72 s shorter on average with the measured window,
with and without silent peers. For five of these eight times the gain showed. Six seeds do
not settle for any of them whether it is more than 0.25 s. With many large votes the
measured window cost traffic too: a 50/25 Mbps node received 15.6 MB per slot, against
12.9 MB with 800 ms. At today's sizes the window that Gossipsub-Plus gives is `200 ms`,
and it was the better one for push-pull too. With one node in ten silent, 99 % of the 500
Mbps nodes that receive no pushes had the block 0.63 s later with `800 ms` than with `200
ms`, and the payload 0.67 s later. Of all nodes that receive pushes, 99 % had them 0.59
and 0.78 s later, in the slowest slot. With `200 ms` a 50/25 Mbps node received 0.3 MB
more per slot, for example 6.9 in place of 6.6 MB when every peer answered.

**Messages larger than 1 MiB.** Gossipsub-Plus asks for a constant that fits the largest
messages, and calls the longer window the safer one if a router cannot tell its load.
With push-pull, the longer window did worse in our simulations. We ran the PQ-Orbit slot
with push-pull for every message, a mean round trip of 110 ms, a 10 Gbps proposer and
every peer answering, on three seeds, and counted the last three of four slots. A
payload of 4.05 MB reached 97 to 100 of the 100 nodes with 50/25 Mbps within 5 s of its
release with `800 ms`, and 79 to 95 of them with `3.2 s`. A payload of 2.03 MB reached
all of them in time with both windows, but 99 % of them had it after 3.60 s with `800
ms`, against 4.01 s with `1.6 s`. Nearly every request was answered, but some answers
were slow, and with the longer window a node waited longer before it asked another peer.
A longer window also gives a peer that withholds the message more time: with `3.2 s`,
two such peers asked one after the other can use up the 5 s. The shorter window cost
traffic: a 50/25 Mbps node received 13.8 MB per slot, against 8.8 MB, with 4.05 MB, and
6.5 MB, against 5.4 MB, with 2.03 MB. On this load a router SHOULD keep `800 ms` for
payloads of 2 and 4 MB too.

**Which peer next.** When the router repeats a request, it follows the order of
Gossipsub-Plus. Among the offers that this order leaves equal, it MAY prefer the peer
whose answer it expects soonest. It learns this from its own earlier requests: how long
the peer's answers took, for small and for large messages, and how much the peer still has
to send to it. If none of the requests sent together to a peer is answered within `W`, the
router SHOULD count one slow answer, for example after `2W`. That is for choosing the next
peer only, and gives no sample for measuring `W`. A peer that the router has not measured
yet counts as an average one.

We ran twelve slots of the PQ-Orbit load on twelve networks, with push-pull for every
message and `W` = 800 ms. We averaged each slot's 99 % time over slots 5 to 12 and the
twelve networks. With one node in five leaving half of the requests unanswered, 99 % of
all nodes had the block after 1.86 s in place of 2.36 s with a random choice, and the
payload after 2.11 s in place of 2.61 s. When every peer answered, both came about 0.15 s
sooner. The 50/25 Mbps nodes did not receive more. Where some peers failed, the busiest
node received, over all twelve slots, 2.6 times as many repeated requests as with a random
choice, and the busiest 50/25 Mbps node 1.7 times as many. In slots 5 to 12, no increase
showed in the 99th percentile of the data that the nodes of a class sent per slot.

## Parameters

| Parameter | Description | Starting value |
|---|---|---|
| `R` | Mesh peers to which a router pushes a message that it forwards, before it subtracts the holders | `2` |

`W` and the other parameters are those of Gossipsub-Plus.

We compared three values of `R` in the PQ-Orbit slot, with push-pull for the block and the
payload. With `R = 4`, a 50/25 Mbps node received 2.0 MB more per slot than with `R = 2`,
and the block arrived 0.43 s sooner. The payload was sooner only on average, which six
seeds do not settle. With `R = 1` it received 0.4 MB less, but when one node in ten never
answered, the payload arrived 0.52 s later. With push-pull for every message and every
peer answering, `R = 4` brought the block 0.55 s and the payload 0.54 s sooner, but the
node received 7.9 MB per slot in place of the 4.7 MB that it received with `R = 2` in the
same runs. `R = 1` saved 0.6 MB, and the payload arrived 0.30 s later. When one node in
ten never answered, `R = 1` also brought the payload 0.36 s later to the 500 Mbps nodes
that receive no pushes.

`R = 4` also shortened the delay at the faster nodes. With push-pull for every message and
a 10 Gbps proposer, 99 % of the 500 Mbps nodes that receive pushes had the block after
1.62 s in place of 2.30 s, and the payload after 1.62 s in place of 2.34 s. The median one
received 7.9 MB in place of 4.9 MB. With Gossipsub-Plus, in other runs, 99 % of the same
nodes had them after 0.70 s and 1.04 s. With a 50/25 Mbps proposer, `R = 4` brought the
block to 99 % of the 10 Gbps nodes 0.45 s sooner, but twelve seeds do not settle whether
more votes were for it. So a network for which this delay matters more than the traffic
SHOULD choose `R = 4`.

## Security considerations

- **Withholding.** A node gets fewer copies without asking, so it depends more on the
  peers it asks. Each peer that announces a message and does not deliver it can cost the
  node one `W`. This is the main cost of push-pull. We simulated the PQ-Orbit slot with
  push-pull for every message and one node in ten announcing messages and never answering.
  99 % of the 50/25 Mbps nodes that receive pushes had the block after 2.78 s in place of
  2.42 s, and the payload after 3.06 s in place of 2.71 s. A peer can also answer fast for
  a while to attract repeated requests, and then withhold a message. We have not simulated
  this.
- **False `IDONTWANT`s.** A peer can send an `IDONTWANT` for a message that it does not
  have. With `R = 2`, two such mesh peers stop a router's pushes under step 4. The other
  mesh peers that need the message still get the push of step 3, or the announcement or
  push of step 5. A node that depends on an announcement that is ignored, or on an answer
  that never comes, can miss its deadline or not get the message at all. An honest
  `IDONTWANT` can mislead too: a node may send it before validation, and then drop or hold
  back the message.
- **Scores.** The score parameter `P₃` of [gossipsub
  v1.1](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.1.md#peer-scoring)
  expects a number of deliveries from each mesh peer. With these rules mesh peers push
  less. Before a network enables them, it SHOULD check that `P₃` still fits. No run has
  scored peers.
- **Who published a message.** The publisher stands out already in gossipsub. In
  [simulations with go-libp2p-pubsub and a message of 1
  MiB](https://notes.ethereum.org/@cskiraly/segmented-source-privacy), a single mesh peer
  could tell who had published it. These rules do not hide the publisher either, and they
  add one more sign: a router pushes its own messages to its whole mesh, but pushes those
  that it forwards to a few mesh peers and announces them to the others. We have not
  measured how much that adds, for large messages or for votes.

## Simulation results

The setup is that of [Gossipsub-Plus](gossipsub-plus.md#simulation-results): 1,000 nodes
with links from 50/25 Mbps to 10 Gbps, three loads, six seeds, and the last three of four
slots in each run. All nodes follow the same rules. One node in ten receives neither
pushes nor immediate announcements. In the PQ-Orbit slot a 10 Gbps node proposes the
block, unless we say otherwise, and in the other two loads a 50/25 Mbps node does. `W` is
800 ms and `R` is 2. The limit on `IHAVE`s is 10, and 512 with push-pull for every
message. The payload's times run from its release. In the PQ-Orbit slot, the times are
those of the 50/25 Mbps nodes that receive pushes, unless we name other nodes, and the
median node is one of these. In the other two loads the times are those of all nodes that
receive pushes, in the slowest of the three slots, and the median is over all 50/25 Mbps
nodes. For the 500 Mbps nodes that receive no pushes, the other two loads have the mean of
the three slots. The column for the block and the payload comes from the runs beside
Gossipsub-Plus. In the other two loads we ran it again beside push-pull for every message,
on the same seeds, and the text compares those runs. Its figures differ a little from the
table's.

| | Plain gossipsub | Gossipsub-Plus | Push-pull for block and payload | Push-pull for every message |
|---|---|---|---|---|
| **The PQ-Orbit slot** | | | | |
| 99 % of the 50/25 Mbps nodes have the block after | 6.55 s | 2.73 s | 3.24 s | 2.42 s |
| 99 % of the 50/25 Mbps nodes have the payload after | 10.51 s | 3.65 s | 3.84 s | 2.71 s |
| 99 % of the 500 Mbps nodes that receive pushes have the block after | 0.68 s | 0.70 s | 2.02 s | 2.04 s |
| 99 % of the 500 Mbps nodes that receive pushes have the payload after | 0.89 s | 1.04 s | 2.01 s | 2.26 s |
| Received by the median 50/25 Mbps node per slot | 74.6 MB | 25.0 MB | 10.5 MB | 4.8 MB |
| 99 % of the 500 Mbps nodes that receive no pushes have the payload after | 1.27 s | 2.38 s | 2.51 s | 2.73 s |
| **Many large votes** | | | | |
| 99 % of the nodes have the block after | 7.63 s | 3.16 s | 3.13 s | 2.67 s |
| 99 % of the nodes have the payload after | not within 11 s | 4.59 s | 3.53 s | 2.29 s |
| Received by the median 50/25 Mbps node per slot | 75.0 MB | 68.4 MB | 59.3 MB | 12.9 MB |
| 99 % of the 500 Mbps nodes that receive no pushes have the payload after | 1.14 s | 2.26 s | 2.40 s | 2.45 s |
| **Today's sizes** | | | | |
| 99 % of the nodes have the block after | 0.20 s | 0.20 s | 0.45 s | 0.45 s |
| 99 % of the nodes have the payload after | 0.97 s | 0.78 s | 1.30 s | 1.29 s |
| Received by the median 50/25 Mbps node per slot | 16.6 MB | 13.3 MB | 11.8 MB | 6.6 MB |
| 99 % of the 500 Mbps nodes that receive no pushes have the payload after | 0.82 s | 1.37 s | 1.60 s | 1.59 s |

- **In the PQ-Orbit slot with a 10 Gbps proposer, push-pull for every message saves
  traffic at every kind of node, but only the 50/25 Mbps nodes have the messages sooner.**
  The median 50/25 Mbps node receives 20.3 MB less per slot (95 % interval 20.0 to 20.5
  MB). The time by which 99 % of these nodes have the block is 0.31 s shorter (0.10 to
  0.53 s), and the payload's 0.94 s (0.43 to 1.46 s). For the faster nodes that receive
  pushes, these times are 1.0 to 1.3 s longer than with Gossipsub-Plus. In two sets of
  runs, 99.9 to 100 % of all nodes that receive pushes had the block by 3 s after the
  slot's start, and all had the payload by 6 s. When one node in ten never answers, 99 %
  of the 50/25 Mbps nodes have the payload 0.48 s sooner (0.27 to 0.69 s), and for the
  block no difference shows.
- **The saving in traffic holds with other queues and with routers that forward later, but
  on average the block then comes no sooner.** In these runs connections share each link
  equally, and routers forward blocks and payloads at once. We changed one or both on
  three seeds of the same slot. With push-pull for every message, the median 50/25 Mbps
  node then received 71 to 80 % less than with Gossipsub-Plus, against 81 % here. With one
  queue per link and a wait of 0.1 s on average before routers forward, the block came
  0.17 s later on average. The payload came 0.7 to 0.8 s sooner with one queue and no wait
  or this short one. With a wait of 0.9 s on average, a high estimate, no gain showed for
  either message. The times with waits include the receiving router's own.
- **Push-pull for the block and the payload alone saves traffic there, and no gain in time
  shows when every peer answers.** The node receives 14.5 MB less. The block's time is
  0.51 s longer (0.18 to 0.85 s). For the payload, six seeds do not settle the difference.
- **With many large votes, push-pull for the block and the payload brings the payload
  sooner to the 50/25 Mbps nodes only.** 90 % of them have it 1.03 s sooner (0.79 to 1.26
  s). 99 % of the 500 Mbps nodes have it 1.02 s later (0.86 to 1.17 s). For the block of
  all nodes together no difference shows. The slowest slot of a run varies much there:
  when we ran the same simulations again beside those with push-pull for every message,
  the block's figure was 3.94 s in place of 3.13 s.
- **At today's sizes push-pull delays.** The links have room, and each pull takes a round
  trip more than a push. With push-pull for every message, no further delay showed than
  with push-pull for the block and the payload. For the 500 Mbps nodes that receive no
  pushes, the payload came 0.22 s later than with Gossipsub-Plus. With many large votes it
  was 0.19 s.
- **`IDONTWANT`s for small messages meet a limit.** In the runs with push-pull for every
  message at today's sizes, the nodes sent an `IDONTWANT` for messages from 100 bytes on.
  go-libp2p-pubsub reads at most ten IDs in one RPC, and at most about 12 % of the IDs
  came after the tenth, so they were lost. In the PQ-Orbit slot it was at most 8 %. A
  router that has more IDs for a peer can split them over several RPCs, but a peer also
  limits those, to 1,000 in a heartbeat. We tested neither a split nor other limits.
- **When a node with a thin uplink proposes, push-pull costs votes in the PQ-Orbit slot.**
  We ran this on twelve seeds, with a 50/25 Mbps node that proposes the block. A voter
  without the block at 3 s votes for an older one. Of the slot's 256 votes, the 50/25 Mbps
  nodes that receive pushes had 93.7 % for its block by 5 s with push-pull for every
  message, 4.9 points fewer than with Gossipsub-Plus (2.1 to 7.7). On six other seeds it
  was 1.1 % with plain gossipsub, 98.4 % with Gossipsub-Plus and 90.3 % with push-pull for
  every message. With plain gossipsub, 41 % of the votes were for the block, but most of
  them came after 5 s. With push-pull for every message, 99 % of the 10 Gbps nodes that
  receive pushes had the block after 3.26 s in place of 2.10 s with Gossipsub-Plus, and
  these nodes cast most of the votes. The time by which 90 % of the nodes that receive no
  pushes had the block was 3.26 s in place of 2.96 s, as the mean of twelve runs. At 3 s,
  76 % of them had it, and 89 % with Gossipsub-Plus. The 50/25 Mbps nodes that receive
  pushes gained in the same runs: they received 4.8 MB per slot in place of 26.6 MB, and
  the times by which 99 % had the block and the payload were 0.72 s and 0.90 s shorter,
  both from the slot's start. The payload's release is not fixed in these runs, because
  the node that sends it waits for the block. With push-pull for the block and the payload
  only, the votes were 3.7 points fewer (2.0 to 5.4). Compared with that, push-pull for
  every message brought the payload 0.16 s later (0.04 to 0.29 s), counted from its
  release, to the 500 Mbps nodes that receive no pushes.

Except in the comparison under "Which peer next", the simulated router repeated a request
at random among the peers that had not failed since their last answer. It chooses the
peers of step 4 by a hash of its own ID, the peer's ID and the message's ID. It also has
the differences that Gossipsub-Plus names for its runs.

[Gossipsub-Plus and Gossipsub-PushPull in
simulation](https://notes.ethereum.org/@cskiraly/gossipsub-plus-pushpull) has the setup
and the other results.

## Prior work

- [*PPPT: Fighting the GossipSub Overhead with Push-Pull Phase
  Transition*](https://ethresear.ch/t/pppt-fighting-the-gossipsub-overhead-with-push-pull-phase-transition/22118)
  proposes to push early and pull late. A router pushes to `max(0, d - h)` peers, where
  `h` is the hop count of the message, and announces it to the rest. Marco Munizaga
  [suggested](https://ethresear.ch/t/pppt-fighting-the-gossipsub-overhead-with-push-pull-phase-transition/22118/3)
  using the `IDONTWANT`s a router has received instead, which needs no hop count in the
  message.
- The [gossipsub v2.0 draft](https://github.com/libp2p/specs/pull/653) also announces a
  message to some mesh peers instead of pushing it, and asks the announcers one after
  another. It adds two control messages, `IANNOUNCE` and `INEED`, and chooses at random
  between push and announcement for each peer. The rules here reuse `IHAVE` and `IWANT`,
  and push less as the message spreads.
- Plumtree combines eager push to some neighbours with lazy announcements to the others
  (Leitão, Pereira and Rodrigues, *Epidemic Broadcast Trees*, 2007).
