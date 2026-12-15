# The "ng" ENR entry

This specification defines the "ng" ENR entry, which signals that a node
implements the [TopDisc] capability for discv5 and is willing to participate in topic
service tables, registrations, and lookups.

## Entry Format

    entry-key   = "ng"
    entry-value = version

Where `version` is an RLP-encoded unsigned integer in canonical form, not a list, identifying
the supported TopDisc protocol version.
A node implementing the version described in the TopDisc document sets:

    ng = 1

## Semantics

A node MUST publish the `ng` entry in its ENR before it can be selected as a
registrar or as a target of topic discovery queries by other nodes. Nodes whose ENR does
not contain `ng`, or whose `ng` value is not understood by the
local implementation, MUST NOT be inserted into local TopDisc service tables and MUST NOT
be selected for topic registration or lookup requests.

The entry does not by itself indicate which services or topics a node advertises. Service
membership is established through TopDisc registrations and observed at runtime; the ENR
entry only signals capability and protocol version compatibility.

Future, non-backwards-compatible revisions of the topic discovery capability MUST bump the
`version` value. Implementations that encounter an unknown version MUST treat the node
as if it did not publish the entry at all. Implementations MAY support multiple versions
simultaneously; the matching rule between local and remote versions is defined by local
policy. A node publishes the single version it speaks on the wire; supporting several means
accepting peers that publish any of them.

## Change Log

### Initial version (2026)

The initial version of the "ng" entry is defined in this document, alongside
the TopDisc specification.

[TopDisc]: ../discv5/discv5-theory.md#topic-based-service-discovery
