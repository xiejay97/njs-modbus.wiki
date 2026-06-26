# Abstract Class: AbstractProtocolLayer

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:32](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L32)

Base class for all Modbus protocol framing layers.

Concrete implementations (TCP, RTU, ASCII) own the wire-specific bytes that
wrap the protocol-agnostic [ApplicationDataUnit](Interface.ApplicationDataUnit): MBAP headers, CRC16
trailers, LRC sums, `:` / `\r\n` delimiters, and timing-driven frame boundaries.

The layer exposes typed callbacks (`onFrame`, `onFrameError`) and a registry
for non-standard function codes so that RTU framing can predict custom
frame lengths without allocating intermediate buffers.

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

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:59](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L59)

Registry of custom function codes for variable-length frame prediction.

Indexed by function-code byte (`0..255`); empty slots are `undefined`.
Concrete layers (especially RTU) use this array to decide how many bytes to
expect before declaring a frame complete.

***

### onFrame?

> `optional` **onFrame?**: (`lazy`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:48](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L48)

Callback invoked when a complete, valid frame is decoded.

#### Parameters

##### lazy

() => [`ModbusFrame`](TypeAlias.ModbusFrame)

#### Returns

`void`

***

### onFrameError?

> `optional` **onFrameError?**: (`lazy`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:50](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L50)

Callback invoked when a malformed or incomplete frame is discarded.

#### Parameters

##### lazy

() => [`FrameErrorEvent`](Interface.FrameErrorEvent)

#### Returns

`void`

***

### PROTOCOL

> `abstract` `readonly` **PROTOCOL**: `"TCP"` | `"RTU"` | `"ASCII"`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:38](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L38)

Wire protocol identifier implemented by this layer.
Set as a `const` literal so downstream type narrowing can distinguish
TCP / RTU / ASCII paths without runtime inspection.

***

### ROLE

> `abstract` **ROLE**: `"MASTER"` | `"SLAVE"`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:45](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L45)

Role of the owning stack.

*   `MASTER` — initiates requests and decodes responses.
*   `SLAVE` — listens for requests and encodes responses.

## Methods

### addCustomFunctionCode()

> **addCustomFunctionCode**(`cfc`): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:68](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L68)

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

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:104](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L104)

Decode incoming wire bytes and invoke `onFrame` / `onFrameError` callbacks.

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

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:117](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L117)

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

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:93](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L93)

Reset any internal framing state (residual bytes, timers, FSM state).
Safe to call when the transport signals a disconnect or when re-syncing.

#### Returns

`void`

`void`.

***

### removeCustomFunctionCode()

> **removeCustomFunctionCode**(`fc`): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:83](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L83)

Remove a previously registered custom function code.

#### Parameters

##### fc

`number`

Function code byte (0..255) to deregister.

#### Returns

`void`

`void`.
