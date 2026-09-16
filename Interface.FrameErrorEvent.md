# Interface: FrameErrorEvent

Defined in: [src/layers/protocol/types.ts:42](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/layers/protocol/types.ts#L42)

Payload emitted with the `frameError` event when a protocol layer discards a
malformed, incomplete, or out-of-spec frame.

## Properties

### fc?

> `optional` **fc?**: `number`

Defined in: [src/layers/protocol/types.ts:65](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/layers/protocol/types.ts#L65)

Modbus function code byte (0..255), extracted from the frame when available.

***

### message

> **message**: `string`

Defined in: [src/layers/protocol/types.ts:50](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/layers/protocol/types.ts#L50)

Human-readable description of the failure; sufficient to diagnose the
problem without reading [raw](#raw).

***

### raw

> **raw**: `Buffer`

Defined in: [src/layers/protocol/types.ts:59](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/layers/protocol/types.ts#L59)

The raw, unprocessable bytes that caused the failure.
This is a snapshot of the bad frame data and is safe to inspect or log.
Its length is capped at the protocol-specific maximum frame length.
For ASCII frames rejected mid-reception, this holds the decoded bytes
collected so far rather than the on-wire hex characters.

***

### transaction?

> `optional` **transaction?**: `number`

Defined in: [src/layers/protocol/types.ts:62](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/layers/protocol/types.ts#L62)

TCP MBAP transaction identifier (big-endian, 16-bit), when available.

***

### type

> **type**: [`FrameErrorEventType`](TypeAlias.FrameErrorEventType)

Defined in: [src/layers/protocol/types.ts:44](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/layers/protocol/types.ts#L44)

Error classification; see [FrameErrorEventType](TypeAlias.FrameErrorEventType).
