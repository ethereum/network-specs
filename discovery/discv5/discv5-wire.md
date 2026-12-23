# Node Discovery Protocol v5 - Wire Protocol

**Protocol version v5.1**

This document specifies the wire protocol of Node Discovery v5.

## Notation

Here we present the notation that is used throughout this document.

`[ .. , .. , .. ]`\
    is recursive encoding as an RLP list\
`a || b`\
    means binary concatenation of `a` and `b`\
`uintN`\
    is an unsigned integer of N bits, encoded as N/8 bytes in big-endian order\
`xor(a, b)`\
    means binary XOR of `a` and `b`\
`sha256(x)`\
    is the SHA256 digest of `x`\
`aesctr_encrypt(key, iv, pt)`\
    is unauthenticated AES/CTR symmetric encryption with the given `key` and `iv`.\
    Size of `key` and `iv` is 16 bytes (AES-128).\
`aesgcm_encrypt(key, nonce, pt, ad)`\
    is AES-GCM encryption/authentication with the given `key`, `nonce` and additional\
    authenticated data `ad`. Size of `key` is 16 bytes (AES-128), size of `nonce` 12 bytes.

## UDP Communication

Node discovery messages are sent as UDP datagrams. Since UDP is a lossy transport, packets
may be received in any order or not at all. Implementations should not re-send packets if
the recipient doesn't respond.

The maximum size of any packet is 1280 bytes. Implementations should not generate or
process packets larger than this size. Most messages are smaller than this limit by
definition, the exception being the NODES message. FINDNODE returns up to 16 records, plus
other data, and TOPICQUERY may also distribute a significantly long list of ENRs. As per
specification the maximum size of an ENR is 300 bytes. A NODES message containing all
FINDNODE response records would be at least 4800 bytes, not including additional data such
as the header. To stay below the size limit, NODES responses are sent as multiple messages
and specify the total number of responses in the message.

The minimum size of any Discovery v5 packet is 63 bytes. Implementations should reject
packets smaller than this size.

Since low-latency communication is expected, implementations should place short timeouts
on request/response interactions. Good timeout values are 500ms for a single
request/response and 1s for the handshake. TopDisc requests use a timeout of 700 ms for each response
packet.

When responding to a request, the response should be sent to the UDP envelope address of
the request.

## Packet Encoding

The protocol deals with three distinct kinds of packets:

- Ordinary message packets, which carry an encrypted/authenticated message.
- WHOAREYOU packets, which are sent when the recipient of an ordinary message packet
  cannot decrypt/authenticate the packet's message.
- Handshake message packets, which are sent following WHOAREYOU. These packets establish a
  new session and carry handshake-related data in addition to the encrypted/authenticated
  message.

In the following definitions, we assume that the sender of a packet has knowledge of its
own 256-bit node ID (`src-id`) and the node ID of the packet destination (`dest-id`). When
sending any packet except WHOAREYOU, the sender also generates a unique 96-bit `nonce`
value.

### Protocol Header

All discovery packets contain a header followed by an optional encrypted and authenticated
message.

Header information is 'masked' using symmetric encryption in order to avoid static
identification of the protocol by firewalls.

    packet        = masking-iv || masked-header || message
    masked-header = aesctr_encrypt(masking-key, masking-iv, header)
    masking-key   = dest-id[:16]
    masking-iv    = uint128   -- random data unique to packet

The `masked-header` contains the actual packet header, which starts with a fixed-size
`static-header`, followed by a variable-length `authdata` section (of size `authdata-size`).

    header        = static-header || authdata
    static-header = protocol-id || version || flag || nonce || authdata-size
    protocol-id   = "discv5"
    version       = 0x0001
    authdata-size = uint16    -- byte length of authdata
    flag          = uint8     -- packet type identifier
    nonce         = uint96    -- nonce of message

Decrypting the masked header data works as follows: The recipient constructs an AES/CTR
stream cipher using its own node ID (`dest-id`) as the key and taking the IV from the
packet. It can then decrypt the `static-header` and verify that `protocol-id` matches the
expected string. If it does, the recipient can read `authdata-size` and unmask the
remaining `authdata`.

Implementations should not respond to packets with mismatching `protocol-id`.

In ordinary message packets and handshake message packets, the packet contains an
authenticated message after the `authdata` section. For WHOAREYOU packets, the `message`
is empty. Implementations must generate a unique `nonce` value for every message packet.

    message       = aesgcm_encrypt(initiator-key, nonce, message-pt, message-ad)
    message-pt    = message-type || message-data
    message-ad    = masking-iv || header

The `flag` field of the header identifies the kind of packet and determines the encoding
of `authdata`, which differs depending on the packet type.

### Ordinary Message Packet (`flag = 0`)

For message packets, the `authdata` section is just the source node ID.

    authdata      = src-id
    authdata-size = 32

![message packet layout](./img/message-packet-layout.png)

### WHOAREYOU Packet (`flag = 1`)

In WHOAREYOU packets, the `authdata` section contains information for the identity
verification procedure. The `message` part of WHOAREYOU packets is always empty. The
`nonce` part of the packet must be set to the `nonce` of the message packet that caused
the WHOAREYOU response.

    authdata      = id-nonce || enr-seq
    authdata-size = 24
    id-nonce      = uint128   -- random bytes
    enr-seq       = uint64    -- ENR sequence number of the requesting node

![whoareyou packet layout](./img/whoareyou-packet-layout.png)

### Handshake Message Packet (`flag = 2`)

For handshake message packets, the `authdata` section has variable size since public key
and signature sizes depend on the ENR identity scheme. For the "v4" identity scheme, we
assume 64-byte signature size and 33 bytes of (compressed) public key size.

`authdata` starts with a fixed-size `authdata-head` component, followed by the ID
signature, ephemeral public key and optional node record.

The `record` field may be omitted if the `enr-seq` of WHOAREYOU is recent enough, i.e.
when it matches the current sequence number of the sending node. If `enr-seq` is zero, the
record must be sent. Node records are encoded and verified as specified in [EIP-778].

Please refer to the [handshake section] for more information about the content of the
handshake packet.

    authdata      = authdata-head || id-signature || eph-pubkey || record
    authdata-head = src-id || sig-size || eph-key-size
    authdata-size = 34 + sig-size + eph-key-size + len(record)
    sig-size      = uint8     -- value: 64 for ID scheme "v4"
    eph-key-size  = uint8     -- value: 33 for ID scheme "v4"

![handshake packet layout](./img/handshake-packet-layout.png)

## Protocol Messages

This section lists all defined messages which can be sent and received. The hexadecimal
value in parentheses is the `message-type`.

The first element of every `message-data` list is the request ID. `request-id` is an RLP
byte array of length <= 8 bytes. For requests, this value is assigned by the requester.
The recipient of a message must mirror the value in the `request-id` element of the
response. The selection of appropriate values for request IDs is left to the implementation.

### PING Request (0x01)

    message-data = [request-id, enr-seq]
    message-type = 0x01
    enr-seq      = local ENR sequence number of sender

PING checks whether the recipient is alive and informs it about the sender's ENR sequence
number.

### PONG Response (0x02)

    message-data   = [request-id, enr-seq, recipient-ip, recipient-port]
    message-type   = 0x02
    enr-seq        = ENR sequence number of sender
    recipient-ip   = 16 or 4 byte IP address of the intended recipient
    recipient-port = recipient UDP port, a 16-bit integer

PONG is the reply to PING.

### FINDNODE Request (0x03)

    message-data = [request-id, [distance₁, distance₂, ..., distanceₙ]]
    message-type = 0x03
    distanceₙ    = requested log2 distance, a non-negative integer

FINDNODE queries for nodes at the given logarithmic distances from the recipient's node
ID. When distance `0` is requested, the result set should contain the recipient's current
record.

The recipient should create the result set by collecting nodes from its local node table
according to the requested distances. Implementations should limit the number of nodes in
the result set. The recommended result limit for FINDNODE queries is 16 nodes.

### NODES Response (0x04)

    message-data = [request-id, total, [ENR, ...]]
    message-type = 0x04
    total        = total number of responses to the request

NODES is sent as a response to FINDNODE, REGTOPIC, or TOPICQUERY. Multiple NODES messages
may be sent as responses to a single query. Implementations may place a limit on the
allowed maximum for `total`. If exceeded, additional responses may be ignored.

When handling NODES as a response to FINDNODE, the recipient should verify that the
received nodes match the requested distances.

When NODES appears as a response to REGTOPIC or TOPICQUERY, it carries auxiliary ENRs:
candidate registrars from the recipient's ordinary node table, which say nothing about whether
those nodes advertise `topic`. The advertisers registered for `topic` are returned in
TOPICNODES.

For each entry `d` in the request's `topic-distance` list, in list order, the recipient
SHOULD return at most one ENR of a node `n` that meets all of these conditions:

- `logdistance(topic, n) = d`. The distance is measured from `topic`, not from the
  recipient's node ID as in FINDNODE.
- The ENR advertises a supported `ng` version.
- The node's endpoint address passes the [relay rule].

When several nodes qualify for a distance, the recipient picks one at random. A distance
with no such node contributes no ENR. An entry that is `0` or above `256` is ignored, a
repeated entry yields at most one ENR, and an empty list requests no auxiliary ENRs. The
recipient MUST NOT return more than `AuxENRLimit = 8` auxiliary ENRs for one request; it
serves the earliest listed distances first, at most the first 8. Unlike FINDNODE,
the recipient need not have verified that the node is alive. See the [theory section on
auxiliary ENRs].

### TALKREQ Request (0x05)

    message-data = [request-id, protocol, request]
    message-type = 0x05

TALKREQ sends an application-level request. The purpose of this message is pre-negotiating
connections made through another application-specific protocol identified by `protocol`.
`protocol` and `request` are RLP byte arrays.

The recipient must respond with a TALKRESP message containing the response to the request.
If the `protocol` is unknown to the recipient, it must respond with a TALKRESP response
containing empty `response` data.

### TALKRESP Response (0x06)

    message-data = [request-id, response]
    message-type = 0x06
    request-id   = request-id of TALKREQ

TALKRESP is the response to TALKREQ. The `response` is a RLP byte array containing the
response data.

### REGTOPIC Request (0x07)

    message-data    = [request-id, topic, ticket, ENR,
                       [topic-distance₁, topic-distance₂, ..., topic-distanceₙ]]
    message-type    = 0x07
    topic           = 32-byte service / topic identifier
    ticket          = opaque byte array containing a ticket previously issued by the
                      recipient registrar; empty (`0x80`) on the first request
    ENR             = current node record of sender
    topic-distanceₙ = positive integer log2 distance from `topic` where the sender's
                      service table `B(topic)` still has space

REGTOPIC asks the recipient registrar to register the sender (identified by `ENR`) for
service `topic`. If the sender has a ticket from a previous request to this
registrar, it must present the ticket; otherwise `ticket` is the empty byte array.

The `topic-distance` list carries the sender's "send me ENRs at these distances" hint to
the recipient: when returning auxiliary ENRs, the recipient should prefer ENRs whose log2
distance to `topic` matches one of the listed values, so the response helps the sender
populate its service table.

The list is in priority order: a recipient that caps the number of auxiliary ENRs serves the
earliest listed distances first. A sender names its closest table bucket as the largest
distance that bucket holds, `257 - depth` for a table of `depth` buckets (239 at depth
18); see the [theory section on service tables].

A decoded REGTOPIC is always answered with a single REGCONFIRMATION response, including
requests that the registrar rejects and requests carrying an invalid, expired or already used
ticket. The recipient may additionally send zero or more NODES responses carrying auxiliary
ENRs (see NODES). It sends no NODES responses when it rejects the request or answers a ticket
presented before its window.

The registrar MUST reject the request if `ENR` is not a valid node record, if its node ID
is not the sender's, if it has no entry for the packet's address family (`ip` for IPv4, `ip6`
for IPv6), if that entry's address differs from the packet's source IP address, or if its
entry for the other family holds an address that is unspecified, a special-purpose address or
a [LAN address]. An IPv4-mapped address, in `ip6` or as the packet's source, is compared and
classified as the IPv4 address it contains. Only IP addresses are compared: the UDP port is ignored. An `ENR` that does not decode as a record makes
the message undecodable and it is not answered; a decoded `ENR` that fails signature
verification is rejected.

See the [theory section on tickets] and [theory section on registrar admission control]
for the registrar's waiting-time semantics.

### REGCONFIRMATION Response (0x08)

    message-data = [request-id, total, ticket, wait-time]
    message-type = 0x08
    request-id   = request-id of REGTOPIC
    total        = total number of responses (REGCONFIRMATION + NODES) to the request, an
                   RLP unsigned integer of at most 255
    ticket       = ticket issued by the registrar for the next request;
                   empty byte array (RLP: `0x80`) when the registration was admitted
                   or rejected
    wait-time    = RLP unsigned integer: milliseconds to wait before submitting the next
                   REGTOPIC with the returned `ticket`. When `ticket` is empty,
                   `wait-time` carries the advertisement lifetime instead, or `0` for a
                   rejection.

REGCONFIRMATION is the response to REGTOPIC. It is sent immediately by the registrar and
plays three roles, distinguished by `ticket` and `wait-time`:

- If `ticket` is the empty byte array and `wait-time` is non-zero, the advertisement is in
  the registrar's ad cache. `wait-time` indicates the advertisement lifetime. The advertiser
  caps it at its own advertisement lifetime `E`.
- If `ticket` is non-empty, the advertisement was not admitted by this request. The
  sender must wait at least `wait-time` milliseconds before sending another REGTOPIC with
  the returned `ticket`, and may abandon the attempt as described in the [theory section on
  the registration procedure]. A registrar SHOULD NOT quote a `wait-time` below `W_min`
  (1,000 ms). An advertiser MUST treat a smaller `wait-time` as `W_min`: it waits at least
  `W_min` before retrying and keeps using the registrar. See the [theory section on
  tickets] and the [theory section on the waiting-time function].
- If `ticket` is the empty byte array and `wait-time` is `0`, the registrar rejected the
  request. `total` is `1`. The advertiser MUST NOT treat the advertisement as admitted and
  adds the registrar to its failed set for `E`. A rejection shows that the registrar is
  reachable; it is not a liveness failure.

When the sender presents a ticket before its window, the registrar answers with the same
`ticket` bytes it received and the remaining wait in `wait-time`, and sends no NODES
responses, as described in the [theory section on tickets].

An advertiser MUST accept any `wait-time` that decodes. A value too large for its local
duration type is saturated to the largest value it can hold, which exceeds any attempt
budget.

The `total` field announces the total number of responses (this REGCONFIRMATION plus any
NODES messages carrying auxiliary ENRs) that the registrar will send for this request.
Responses may arrive in any order and are matched by `request-id`. The registrar sets the
same `total` in every response; the requester uses the value of the first response it
receives.

### TOPICQUERY Request (0x09)

    message-data    = [request-id, topic,
                       [topic-distance₁, topic-distance₂, ..., topic-distanceₙ]]
    message-type    = 0x09
    topic           = 32-byte service / topic identifier
    topic-distanceₙ = positive integer log2 distance from `topic` where the sender's
                      service table `B(topic)` still has space

TOPICQUERY asks the recipient to return registered advertisers for the given `topic` from
its ad cache. The recipient sends zero or more TOPICNODES responses containing matching
advertiser ENRs, and may additionally send zero or more NODES responses carrying
auxiliary ENRs (see NODES). A recipient with neither advertisements nor auxiliary ENRs to
return sends a single empty TOPICNODES response with `total` set to `1`.

The `topic-distance` list serves the same purpose as in REGTOPIC: it tells the recipient
which log2 distances from `topic` the sender's service table still has room for, so the
recipient can choose useful auxiliary ENRs to include in its NODES responses. The list is in priority order, as in REGTOPIC. A discoverer lists the distances from farthest to closest to `topic`.

See the [theory section on lookup responses] for the registrar side, the [theory section on
the lookup procedure] for how the discoverer uses the responses, and the [theory section on
parameters] for `F_return`.

### TOPICNODES Response (0x0A)

    message-data = [request-id, total, [ENR, ...]]
    message-type = 0x0a
    request-id   = request-id of TOPICQUERY
    total        = total number of responses (NODES + TOPICNODES) to the request, an RLP
                   unsigned integer of at most 255

TOPICNODES is the dedicated response to TOPICQUERY carrying advertiser ENRs that are
currently registered for the requested topic in the recipient's ad cache. Multiple
TOPICNODES messages may be sent for a single TOPICQUERY.

The `total` field announces the total number of responses (TOPICNODES messages plus any
NODES messages carrying auxiliary ENRs) the recipient will send for this request. As for
REGTOPIC, responses may arrive in any order and the first `total` received applies.
The requester waits for at most `QueryRespLimit` responses. A reply that reaches this limit
before the announced `total` ends early, and the [theory section on registrar selection]
specifies when such a reply still counts as an answer.
Implementations may also limit list lengths and the
number of ENRs per response; see the [theory section on response limits] for the limits.

The recipient MUST NOT return expired advertisements from its ad cache and MUST NOT return
more than `F_return` advertisements for one query. When the ad cache contains more than
`F_return` advertisements for the topic, the recipient SHOULD return a pseudo-random subset
of `F_return` of them, as specified in the [theory section on lookup responses].

TOPICNODES carries only registered advertisers. Auxiliary routing information for the
sender's service table is carried separately via NODES responses.

## Test Vectors

A collection of test vectors for this specification, including the TopDisc messages, can be
found at [discv5 wire test vectors].

[handshake section]: ./discv5-theory.md#handshake-steps
[theory section on tickets]: ./discv5-theory.md#tickets
[theory section on the registration procedure]: ./discv5-theory.md#registration-procedure
[theory section on registrar admission control]: ./discv5-theory.md#admission-control
[theory section on the waiting-time function]: ./discv5-theory.md#waiting-time-function
[theory section on lookup responses]: ./discv5-theory.md#lookup-responses
[theory section on the lookup procedure]: ./discv5-theory.md#lookup-procedure
[theory section on registrar selection]: ./discv5-theory.md#registrar-selection
[theory section on auxiliary ENRs]: ./discv5-theory.md#auxiliary-enr-selection
[theory section on service tables]: ./discv5-theory.md#service-tables
[relay rule]: ./discv5-theory.md#auxiliary-enr-selection
[LAN address]: ./discv5-theory.md#ip-similarity-tree
[theory section on parameters]: ./discv5-theory.md#parameters
[EIP-778]: ../enr.md
[theory section on response limits]: ./discv5-theory.md#response-splitting
[discv5 wire test vectors]: ./discv5-wire-test-vectors.md
