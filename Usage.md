# Usage

## Installation

Add SwiftAvroCore to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/lynixliu/SwiftAvroCore.git", from: "1.3.0"),
],
targets: [
    .target(name: "MyApp", dependencies: [
        .product(name: "SwiftAvroCore", package: "SwiftAvroCore"),
    ]),
]
```

---

## Encoding and decoding

```swift
import SwiftAvroCore

struct Sensor: Codable, Equatable {
    let id: Int32
    let temperature: Double
}

let schema = """
{
  "type": "record", "name": "Sensor",
  "fields": [
    { "name": "id",          "type": "int"    },
    { "name": "temperature", "type": "double" }
  ]
}
"""

let avro = Avro()
let parsed = avro.decodeSchema(schema: schema)!

let original = Sensor(id: 1, temperature: 22.5)
let encoded: Data = try avro.encodeFrom(original, schema: parsed)
let decoded: Sensor = try avro.decodeFrom(from: encoded, schema: parsed)
```

### JSON wire format

```swift
avro.setAvroFormat(option: .AvroJson)
let jsonData: Data = try avro.encodeFrom(original, schema: parsed)
```

---

## Schema evolution

When the writer (producer) and reader (consumer) use different schema versions, pass both to the decoder:

```swift
struct SensorV2: Codable {
    let id: Int32
    let temperature: Double
    let location: String   // new field with default
}

let readerSchema = avro.decodeSchema(schema: v2SchemaJSON)!
let evolved: SensorV2 = try avro.decodeFrom(
    from: encoded,
    schema: readerSchema,
    writerSchema: parsed
)
```

---

## Object Container Files

```swift
import SwiftAvroCore

// Writing
var container = try AvroFileObjectContainer(schema: schema, syncMarker: syncMarker)
let fileData = try await container.write(objects: records)
try fileData.write(to: url)

// Reading
var reader = try AvroFileObjectContainer(schema: schema, syncMarker: syncMarker)
let fileData = try Data(contentsOf: url)
let records: [Sensor] = try await reader.read(from: fileData, as: Sensor.self)

// Streaming (large files)
for try await sensor in await reader.stream(from: fileData, as: Sensor.self) {
    process(sensor)
}

// Schema evolution on read
let evolved: [SensorV2] = try await reader.read(
    from: fileData, as: SensorV2.self, readerSchema: v2SchemaJSON
)
```

### With compression (requires SwiftAvroRpc)

```swift
import SwiftAvroRpc

let rpc = SwiftAvroRpc()
let container = try await rpc.makeContainer(
    schema: schema,
    codecName: AvroReservedConstants.deflateCodec
)
let fileData = try await container.write(objects: records)
```

---

## IPC framing

```swift
import SwiftAvroCore

var payload = Data([1, 2, 3, 4, 5, 6, 7, 8])

// Wrap in Avro IPC length-prefixed frames
let framed: Data = payload.framing(maxFrameLength: 4)

// Parse frames back
let frames: [Data] = framed.deFraming()  // [[1,2,3,4], [5,6,7,8]]

// Deframe and concatenate in one step
let reassembled: Data = framed.deFramed()  // [1,2,3,4,5,6,7,8]
```

---

## IPC handshake and request/response

For a complete working example see [`Tests/SwiftAvroCoreTests/AvroIPCRequestResponseTest.swift`](https://github.com/lynixliu/SwiftAvroCore/blob/master/Tests/SwiftAvroCoreTests/AvroIPCRequestResponseTest.swift).

```swift
import SwiftAvroCore

let avro    = Avro()
let context = AvroIPCContext(...)

let server = avro.makeIPCResponse(serverHash: serverHash, serverProtocol: myProtocol)
let client = try avro.makeIPCRequest(clientHash: clientHash, clientProtocol: myProtocol, session: session)

// Encode a call
let callData = try await client.encodeCall(
    avro: avro, messageName: "hello",
    parameters: [Greeting(message: "hi")],
    serverHash: serverHash, session: session
)

// Server resolves and responds
let (handshake, callPayload) = try await server.resolveHandshake(
    avro: avro, from: callData, session: session
)
```

---

## TCP RPC server and client (SwiftAvroRpc — 2.0)

> `SwiftAvroRpc` is coming in version 2.0 as a separate SPM product in this repo.
> Full documentation will be added once [#50](https://github.com/lynixliu/SwiftAvroCore/issues/50) lands.

```swift
// Preview API — subject to change
import SwiftAvroRpc

let rpc = SwiftAvroRpc()

let server = try await rpc.makeServer(AvroIPCServerConfig(
    transport: TCPTransport(host: "0.0.0.0", port: 9090),
    context: try await rpc.makeIPCContext(),
    serverHash: SwiftAvroRpc.md5Hash(of: myProtocol),
    serverProtocol: myProtocol,
    handler: MyHandler()
))

let client = try await rpc.makeClient(AvroIPCClientConfig(
    transport: TCPTransport(host: "127.0.0.1", port: 9090),
    context: try await rpc.makeIPCContext(),
    clientHash: SwiftAvroRpc.md5Hash(of: myProtocol),
    clientProtocol: myProtocol,
    serverHash: SwiftAvroRpc.md5Hash(of: myProtocol)
))

let response: Greeting = try await client.call(
    messageName: "hello",
    parameters: [Greeting(message: "hi")],
    as: Greeting.self
)
```
