# Abstract Class: AbstractProtocolLayer

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:34](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L34)

Base class for all Modbus protocol framing layers.

Concrete implementations (TCP, RTU, ASCII) own the wire-specific bytes that
wrap the protocol-agnostic [ApplicationDataUnit](Interface.ApplicationDataUnit): MBAP headers, CRC16
trailers, LRC sums, `:` / `\r\n` delimiters, and timing-driven frame boundaries.

The layer exposes typed callbacks (`onFrame`, `onFrameError`) for eager
delivery, plus lazy variants (`onFrameLazy`, `onFrameErrorLazy`) for
consumers that only need the payload when an observer is actually attached.
It also owns a registry for non-standard function codes so that RTU framing
can predict custom frame lengths without allocating intermediate buffers.

## Extended by

*   [`AsciiProtocolLayer`](Class.AsciiProtocolLayer)
*   [`RtuProtocolLayer`](Class.RtuProtocolLayer)
*   [`TcpProtocolLayer`](Class.TcpProtocolLayer)

## Constructors

### Constructor

> **new AbstractProtocolLayer**(): `AbstractProtocolLayer`

#### Returns

`AbstractProtocolLayer`

## Properties

### customFunctionCodes

> **customFunctionCodes**: ([`CustomFunctionCode`](Interface.CustomFunctionCode) | `undefined`)\[]

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:88](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L88)

Registry of custom function codes for variable-length frame prediction.

Indexed by function-code byte (`0..255`); empty slots are `undefined`.
Concrete layers (especially RTU) use this array to decide how many bytes to
expect before declaring a frame complete.

***

### onFrame?

> `optional` **onFrame?**: (`frame`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:50](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L50)

Callback invoked when a complete, valid frame is decoded. Receives the frame eagerly.

#### Parameters

##### frame

[`ModbusFrame`](TypeAlias.ModbusFrame)

#### Returns

`void`

***

### onFrameError?

> `optional` **onFrameError?**: (`event`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:54](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L54)

Callback invoked when a malformed or incomplete frame is discarded. Receives the event eagerly.

#### Parameters

##### event

[`FrameErrorEvent`](Interface.FrameErrorEvent)

#### Returns

`void`

***

### onFrameErrorLazy?

> `optional` **onFrameErrorLazy?**: (`lazy`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:56](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L56)

Callback invoked when a malformed or incomplete frame is discarded. Receives a lazy producer.

#### Parameters

##### lazy

() => [`FrameErrorEvent`](Interface.FrameErrorEvent)

#### Returns

`void`

***

### onFrameLazy?

> `optional` **onFrameLazy?**: (`lazy`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:52](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L52)

Callback invoked when a complete, valid frame is decoded. Receives a lazy producer.

#### Parameters

##### lazy

() => [`ModbusFrame`](TypeAlias.ModbusFrame)

#### Returns

`void`

***

### onTransactionId?

> `optional` **onTransactionId?**: (`transactionId`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:79](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L79)

Callback invoked when the framing layer has parsed enough of a new inbound
frame to identify the request it answers.

*   **TCP** - fires once the 7-byte MBAP header is validated, carrying the
    transaction id parsed from header bytes 0-1 so a concurrent master can
    attribute the response-start to one specific in-flight request. Emitted
    only when the frame is not yet complete in the current chunk; a frame that
    completes synchronously is delivered via `onFrame`, which settles the
    exchange directly.
*   **RTU / ASCII** - never emitted (no transaction id). The master instead
    marks the single in-flight request as responded straight from the pipeline
    `data` event, since these transports are never concurrent.

The master uses this to set a per-request "responded" flag so the response
(first-byte) timer does not reject once the slave has started answering.

Slaves leave this unset; the guard is `if (this.onTransactionId)` so the cost
is a single branch on the decode hot path when no consumer is attached.

#### Parameters

##### transactionId

`number`

MBAP transaction id parsed from the inbound header.

#### Returns

`void`

***

### PROTOCOL

> `abstract` `readonly` **PROTOCOL**: `"TCP"` | `"RTU"` | `"ASCII"`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:40](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L40)

Wire protocol identifier implemented by this layer.
Set as a `const` literal so downstream type narrowing can distinguish
TCP / RTU / ASCII paths without runtime inspection.

***

### ROLE

> `abstract` **ROLE**: `"MASTER"` | `"SLAVE"`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:47](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L47)

Role of the owning stack.

*   `MASTER` — initiates requests and decodes responses.
*   `SLAVE` — listens for requests and encodes responses.

## Methods

### addCustomFunctionCode()

> **addCustomFunctionCode**(`cfc`): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:97](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L97)

Register a custom function code for framing-level length prediction.

#### Parameters

##### cfc

[`CustomFunctionCode`](Interface.CustomFunctionCode)

Custom function code descriptor.

#### Returns

`void`

`void`.

#### Throws

When `cfc.fc` is not an integer in `0..255`.

***

### decode()

> `abstract` **decode**(`data`): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:135](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L135)

Decode incoming wire bytes and invoke `onFrame` / `onFrameError` callbacks,
falling back to `onFrameLazy` / `onFrameErrorLazy` when the eager variants are
not registered.

Implementations may retain unprocessed trailing bytes internally to handle
fragmented or coalesced network chunks.

#### Parameters

##### data

`Buffer`

Raw bytes received from the transport. Must not be modified.

#### Returns

`void`

`void`.

***

### encode()

> `abstract` **encode**(`unit`, `fc`, `data`, `transaction?`): `Buffer`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:148](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L148)

Encode a protocol-agnostic ADU into wire bytes.

#### Parameters

##### unit

`number`

Unit / slave address byte (0..247 per spec).

##### fc

`number`

Modbus function code byte (0..255, bit 0x80 reserved for exceptions).

##### data

`Buffer`

PDU payload bytes (everything after the function code, before the checksum).

##### transaction?

`number`

TCP MBAP transaction identifier (16-bit unsigned, big-endian
on the wire). Ignored by RTU/ASCII; for TCP masters, omitting auto-increments.

#### Returns

`Buffer`

The fully framed wire buffer, ready for the transport layer.

#### Throws

When the payload exceeds the protocol-specific maximum PDU length.

***

### flush()

> **flush**(): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:122](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L122)

Reset any internal framing state (residual bytes, timers, FSM state).
Safe to call when the transport signals a disconnect or when re-syncing.

#### Returns

`void`

`void`.

***

### removeCustomFunctionCode()

> **removeCustomFunctionCode**(`fc`): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:112](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/abstract-protocol-layer.ts#L112)

Remove a previously registered custom function code.

#### Parameters

##### fc

`number`

Function code byte (0..255) to deregister.

#### Returns

`void`

`void`.
