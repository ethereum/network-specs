# QUIC transport for node-to-node connections

This document specifies a QUIC-based transport protocol for Ethereum nodes.  For
connections from browsers, see [WebTransport].

## Node Identity

Currently, the "v4" identity scheme is used for node identity, i.e. the node ID is derived
from the secp256k1 key which is specified in ENR.

Once ENRs use an identity scheme based on the PQ key (see [Post-quantum ENR]), the node ID
is computed by hashing the ML-DSA public key obtained during the TLS handsdhake.

The "v4" identity scheme will be still used during the transition period. Since the ENR of
the other side is not delivered to the server via QUIC handshake, the server should
request ENR to the client by [Record Exchange](#record-exchange). Both sides must check
that the certificate hash used for the handshake equals the `qh` of ENR.

TBD: ENR format

## Connection Setup

We assume that the client has knowledge of a recent ENR of the server. A connection is
established using QUIC against the `quic` port listed in the server's ENR.

### TLS Certificate

Both nodes must present one self-signed TLS certificate. For nodes which support
[WebTransport], the certificate must expire in a time of less than 2 weeks at the time of
the handshake. Otherwise the expiry can be set to any date.

To request mutual TLS authentication, the server sends a TLS `CertificateRequest` during
the handshake. The `signature_algorithms` extension of the request must be `mldsa44`.

The subject public key of the certificate is the ML-DSA-44 node key. Both sides must
verify the hash of the certificate against the hash of certificate of the peer's ENR (see
[Node Identity](#node-identity)).

### TLS Handshake

The TLS configuration must include support for the `X25519MLKEM768` key exchange group.

Both server and client must list `ethp2p/1` among the tokens in the ALPN.  At the end of
the handshake, the outcome of ALPN protocol negotiation is `ethp2p/1`.

However, the list of protocols announced by the client will include additional information
(see [Record Exchange]). A server which also accepts browser connections on the same port
can use the ALPN to distinguish between the two connections. For clients who announce both
`ethp2p/1` and `h3`, the server must prefer `ethp2p/1`.

### Session Resumption

Nodes should support TLS session resumption with a large cache of previous session state.
Both endpoints perform [Record Exchange](#record-exchange) on a resumed connection, to
update their known ENR of the other side.

If a node's capabilities change, the node must discard all the stored sessions and must
not accept session tickets issued before.

Implementations may keep the ENR and [Hello](#hello) of the other side corresponding to
the certificate used for handshake with the session state. (TODO)

## Record Exchange

### Record Exchange during handshake

During the handshake, both endpoints must tell each other which ENR of the other side they
have, and send their own ENR only if the other side does not have the current one.

The client first includes `enr` entry in the ALPN list of its `ClientHello`. From this
entry, the server can know the node ID of the client, and which ENR of the server the
client has. The remaining steps of the exchange happen on the base stream, immediately
after the TLS Finished message of each side.

      known-record = "enr/" || node-id || "/" || server-enr-hash

- `node-id` is the node ID of the client, as defined by ENR
- `server-enr-hash` is the hash of the server's ENR as known to the client.

The hash of an ENR is the keccak256 hash of its RLP encoding, including the signature.

      Client                                                           Server

      ClientHello
        + ALPN: "ethp2p/1", ..., `enr`         -------->
                                                                  ServerHello
                                                        {EncryptedExtensions}
                                                         {CertificateRequest}
                                                                {Certificate}
                                                          {CertificateVerify}
                                                                   {Finished}
                                               <--------       [ServerRecord]
      {Certificate}
      {CertificateVerify}
      {Finished}
      [ClientRecord]                           -------->

      {} messages defined in TLS 1.3 handshake
      [] messages on the base stream

After learning about the node ID of the client from `enr`, the server uses it to look up
the client's ENR in its cache. Note that at this point the node ID is not verified yet, it
will be verified later in the handshake. The server opens the first bidirectional stream
as a base stream (stream id: 1) at this point and sends [ServerRecord](#serverrecord) as
0.5 RTT data, immediately after sending `ServerHello`. This message contains the server's
current ENR (unless the `server-enr-hash` shows that client already has it) and the
metadata of ENR which the server has stored for the client's node ID.

The client sends [ClientRecord](#clientrecord) as 1-RTT data immediately after its TLS
`Finished` message, on the base stream. The message contains the client's current ENR if
it differs from the `client-enr-hash` provided by the server, otherwise the message is
empty.

After receiving the ENR of the client, server must check that the node ID given in the
ALPN is equal to the ID of the ENR. Both endpoints must check the ENR against the TLS
certificate of the other side, as described in [Node Identity](#node-identity). If any
check fails, the connection is closed.

Both [ServerRecord](#serverrecord) and [ClientRecord](#clientrecord) can be coalesced with
the previous Finished message of the sender.

#### Record Exchange in active session (TODO)

When the ENR of an endpoint changes while the connection is active, the same exchange is
used. The client sends `known-record` in its ALPN and the endpoint sends
[ServerRecord](#serverrecord) or [ClientRecord](#clientrecord). Both sides perform the
same checks as during the handshake.

TODO: 0-RTT allow / not

## Capability Exchange

'Capabilities' are named protocols supported by the node.  Each capability has a name and
version number. A node may support multiple capabilities and also multiple versions of the
same capability.

On each connection, only one version of a given capability is active. The process of
determining the shared capabilities is called 'capability exchange', and it is performed
at the same time as the [Record Exchange](#record-exchange). Both endpoints send a
[Hello](#hello) message on the base stream, directly after [ServerRecord] or
[ClientRecord] message, depending on their role in the connection.

No capability messages may be sent until a Hello is received. This means any QUIC streams
opened by the peer before it sent Hello are closed immediately and the connection is
aborted.

### Capability Version Negotiation

After the exchange of Hello messages, both sides are aware of the lists of supported
capabilities.

The capabilities used on the connection are those which appear in both lists.  If multiple
versions of the same protocol are shared, only the highest version is used. If no
capability is shared, the connection is closed.

For example, if both endpoints support `eth/71` and `eth/72`, then capability `eth/72` is
selected as active.

## Connection Termination

Either endpoint can terminate the connection at any time by closing the QUIC connection.
The application error code of the `CONNECTION_CLOSE` frame carries the `reason`.

TODO reason table TODO handling of case where a capability wants to disconnect the peer

## Stream Management

All communication on an established connection happens in the context of a stream.  The
first bidirectional stream opened by the server (stream ID 1) is called the "base stream",
and is reserved for internal messages.

After the handshake, either peer may open a stream (with ID > 1) at any time in either
direction, and a name is assigned to the stream: the opening peer sends `0x00` followed by
an unsigned varint counting the stream name and a trailing newline.

```
0x00<unsigned-varint-length><stream-name>\n
```

The opening peer may send application data immediately after the declaration, without
waiting for a response.

The receiving peer reads the stream name before decoding further application data.  On a
first byte other than `0x00`, it must reset the stream with error code `0x00`.

It then checks the `stream-name` against the active capabilities.  If the stream is
recognized by any negotiated capability handler, it accepts the stream, sends no
negotiation response, and gives the stream to the handler.

If the proposed stream name is not handled by any capability, the receiving peer resets
the stream with error code `0x01` (protocol not supported). Note the QUIC connection is
not closed in this case, and further streams may be opened.

TODO: streams of execution protocols should be named same as the capability

## Base Stream Messages

The base stream (stream ID 1) is reserved for internal messages of the transport.  All
messages on this stream are encoded using ProtocolBuffers.  The type of message is
identified by a one-byte prefix, the `type`.

Defined messages are listed below.

### ServerRecord (type 0x1)

```protobuf
message ServerRecord {
  bytes clientHash = 1;
  optional bytes serverENR = 2;
}
```

### ClientRecord (type 0x2)

```protobuf
message ClientRecord {
  optional bytes clientENR = 1;
}
```

### Hello (type 0x3)

```protobuf
message Hello {
  string clientName = 1;
  repeated string capabilities = 2;
}
```

[disconnect reason]: ./rlpx.md#disconnect-0x01 
[Sub-Protocol Messaging]: ./webtransport.md#sub-protocol-messaging
[WebTransport]: ./webtransport.md 

[Post-quantum ENR]: https://github.com/ethereum/network-specs/issues/294 
[multistream v2]: https://github.com/libp2p/specs/pull/769 
