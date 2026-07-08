# Interface: FrameErrorEvent

Defined in: [src/layers/protocol/types.ts:42](https://github.com/xiejay97/njs-modbus/blob/2d71b71e9af894782e9304983d8eddf4daa9501a/src/layers/protocol/types.ts#L42)

Payload emitted with the `frameError` event when a protocol layer discards a
malformed, incomplete, or out-of-spec frame.

## Properties

### fc?

> `optional` **fc?**: `number`

Defined in: [src/layers/protocol/types.ts:63](https://github.com/xiejay97/njs-modbus/blob/2d71b71e9af894782e9304983d8eddf4daa9501a/src/layers/protocol/types.ts#L63)

Modbus function code byte (0..255), extracted from the frame when available.

***

### message

> **message**: `string`

Defined in: [src/layers/protocol/types.ts:50](https://github.com/xiejay97/njs-modbus/blob/2d71b71e9af894782e9304983d8eddf4daa9501a/src/layers/protocol/types.ts#L50)

Human-readable description of the failure; sufficient to diagnose the
problem without reading [raw](#raw).

***

### raw

> **raw**: `Buffer`

Defined in: [src/layers/protocol/types.ts:57](https://github.com/xiejay97/njs-modbus/blob/2d71b71e9af894782e9304983d8eddf4daa9501a/src/layers/protocol/types.ts#L57)

The raw, unprocessable bytes that caused the failure.
This is a snapshot of the bad frame data and is safe to inspect or log.
Its length is capped at the protocol-specific maximum frame length.

***

### transaction?

> `optional` **transaction?**: `number`

Defined in: [src/layers/protocol/types.ts:60](https://github.com/xiejay97/njs-modbus/blob/2d71b71e9af894782e9304983d8eddf4daa9501a/src/layers/protocol/types.ts#L60)

TCP MBAP transaction identifier (big-endian, 16-bit), when available.

***

### type

> **type**: [`FrameErrorEventType`](TypeAlias.FrameErrorEventType)

Defined in: [src/layers/protocol/types.ts:44](https://github.com/xiejay97/njs-modbus/blob/2d71b71e9af894782e9304983d8eddf4daa9501a/src/layers/protocol/types.ts#L44)

Error classification; see [FrameErrorEventType](TypeAlias.FrameErrorEventType).
