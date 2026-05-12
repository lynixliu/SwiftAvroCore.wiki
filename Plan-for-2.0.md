# Plan for 2.0

Version 2.0 expands SwiftAvroCore from a pure codec library into the complete SwiftAvro stack by adding two new SPM products — `SwiftAvroRpc` and `SwiftAvroCluster` — without breaking any existing `SwiftAvroCore` consumers.

## What already landed (pre-release)

| Change | Detail |
|---|---|
| `Data.framing()` / `deFraming()` made public | Were missing from Core despite the IPC compliance claim; now correctly part of Core |
| `AvroFileObjectContainer` moved to Core | Async actor wrapper for Object Container files; previously in SwiftAvroRpc |
| `AvroContainerError` extended | Added `encodingFailed` and `decodingFailed` cases; added `Sendable` conformance |
| Minimum macOS bumped to 12.0 | Required for `actor` and `AsyncThrowingStream` used by `AvroFileObjectContainer` |

## Open issues

| Issue | Title | Status |
|---|---|---|
| [#50](https://github.com/lynixliu/SwiftAvroCore/issues/50) | Add SwiftAvroRpc as a new SPM product | Open |
| [#51](https://github.com/lynixliu/SwiftAvroCore/issues/51) | Add service layer to SwiftAvroRpc product | Open |
| [#52](https://github.com/lynixliu/SwiftAvroCore/issues/52) | Add SwiftAvroCluster as a third SPM product | Open |
| [#53](https://github.com/lynixliu/SwiftAvroCore/issues/53) | Update README for 2.0 | Open |
| [#54](https://github.com/lynixliu/SwiftAvroCore/issues/54) | Release 2.0 | Open |

Track progress on the [SwiftAvro 2.0 project board](https://github.com/users/lynixliu/projects/1).

## Target package layout

```
SwiftAvroCore (repo)
├── Sources/
│   ├── SwiftAvroCore/          — codec, schema, framing, IPC protocol, file container
│   ├── SwiftAvroRpc/           — NIO transport, TCP/HTTP server & client, service layer
│   └── SwiftAvroCluster/       — ClusterNode, HealthMonitor, ServiceRegistry
└── Tests/
    ├── SwiftAvroCoreTests/
    ├── SwiftAvroRpcTests/
    └── SwiftAvroClusterTests/
```

## Dependency breakdown

```
SwiftAvroCluster  →  SwiftAvroRpc  →  SwiftAvroCore
                       ↓                   ↓
                     swift-nio         Foundation only
                     NIOSSL
               swift-distributed-actors (Cluster only)
```

A consumer who only uses `SwiftAvroCore` pulls in **zero** NIO or cluster dependencies.

## Migration guide (1.x → 2.0)

- **No breaking changes** to existing `SwiftAvroCore` public API.
- `AvroFileObjectContainer` moves from `SwiftAvroRpc` to `SwiftAvroCore` — consumers who imported it from Rpc will find it in Core automatically once they update their package dependency.
- `AvroContainerError` gains two new cases (`encodingFailed`, `decodingFailed`) and `Sendable` — exhaustive switches need updating.
- Minimum macOS deployment target raised from 10.13 to **12.0**.
