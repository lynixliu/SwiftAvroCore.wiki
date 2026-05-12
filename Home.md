# SwiftAvroCore Wiki

SwiftAvroCore implements the full [Apache Avro™](https://avro.apache.org) specification for Swift — schema parsing, binary and JSON encoding/decoding, schema evolution, IPC framing and handshake, and async container file I/O.

It is the foundation of the **SwiftAvro** stack, which is growing into three layered products in version 2.0:

| Product | What it adds | Platforms |
|---|---|---|
| `SwiftAvroCore` | Codec, schema, framing, IPC protocol, async file container | macOS 12+, iOS 15+ |
| `SwiftAvroRpc` *(2.0)* | NIO transport, TCP/HTTP server & client, gRPC-style service layer | macOS 15+, iOS 18+ |
| `SwiftAvroCluster` *(planned)* | Distributed membership, service registry, health monitor | macOS 15+ |

## Pages

- [[Usage]] — how to use SwiftAvroCore today (codec, IPC, file container)
- [[Plan for 2.0]] — roadmap and open issues for the 2.0 release

## Branches

| Branch | Purpose |
|---|---|
| `master` | Latest stable release |
| `develop` | Integration branch — all tests pass, not production-ready |
| feature branches | Merged to `develop` when complete |

## Links

- [GitHub Project — SwiftAvro 2.0](https://github.com/users/lynixliu/projects/1)
- [Issue tracker](https://github.com/lynixliu/SwiftAvroCore/issues)
- [Apache Avro specification](https://avro.apache.org/docs/current/specification/)
