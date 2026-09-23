# Class: AsciiProtocolLayer

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:106](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/ascii-protocol-layer.ts#L106)

Modbus ASCII protocol framing layer.

Frames begin with a colon (`:`), carry two hex characters per byte, and end
with `\r\n`. An LRC sum-of-bytes checksum immediately precedes the CRLF. The
layer parses frames from arbitrary byte chunks using a small FSM and supports
strict uppercase hex or lenient lowercase hex.

Fragmented reception stages decoded bytes (not hex characters) in a 256-byte
buffer with a running LRC accumulator: each arriving hex character folds into
a pending nibble or completes a byte, so end-of-frame validation is O(1) and
the staged frame is emitted with a single copy. Because the on-wire hex
characters are never retained, the `buffer` / `raw` fields of events emitted
from this path report the decoded frame bytes (unit + FC + PDU + LRC).

## Extends

*   [`AbstractProtocolLayer`](Class.AbstractProtocolLayer)

## Constructors

### Constructor

> **new AsciiProtocolLayer**(`role`, `options?`): `AsciiProtocolLayer`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:132](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/ascii-protocol-layer.ts#L132)

#### Parameters

##### role

`"MASTER"` | `"SLAVE"`

`'MASTER'` for request issuance / response decoding,
`'SLAVE'` for request decoding / response issuance.

##### options?

[`AsciiProtocolLayerOptions`](Interface.AsciiProtocolLayerOptions) = `{}`

ASCII framing options.

#### Returns

`AsciiProtocolLayer`

A new AsciiProtocolLayer instance.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`constructor`](Class.AbstractProtocolLayer#constructor)

## Properties

### customFunctionCodes

> **customFunctionCodes**: ([`CustomFunctionCode`](Interface.CustomFunctionCode) | `undefined`)\[]

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:88](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/abstract-protocol-layer.ts#L88)

Registry of custom function codes for variable-length frame prediction.

Indexed by function-code byte (`0..255`); empty slots are `undefined`.
Concrete layers (especially RTU) use this array to decide how many bytes to
expect before declaring a frame complete.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`customFunctionCodes`](Class.AbstractProtocolLayer#customfunctioncodes)

***

### onFrame?

> `optional` **onFrame?**: (`frame`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:50](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/abstract-protocol-layer.ts#L50)

Callback invoked when a complete, valid frame is decoded. Receives the frame eagerly.

#### Parameters

##### frame

[`ModbusFrame`](TypeAlias.ModbusFrame)

#### Returns

`void`

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrame`](Class.AbstractProtocolLayer#onframe)

***

### onFrameError?

> `optional` **onFrameError?**: (`event`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:54](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/abstract-protocol-layer.ts#L54)

Callback invoked when a malformed or incomplete frame is discarded. Receives the event eagerly.

#### Parameters

##### event

[`FrameErrorEvent`](Interface.FrameErrorEvent)

#### Returns

`void`

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrameError`](Class.AbstractProtocolLayer#onframeerror)

***

### onFrameErrorLazy?

> `optional` **onFrameErrorLazy?**: (`lazy`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:56](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/abstract-protocol-layer.ts#L56)

Callback invoked when a malformed or incomplete frame is discarded. Receives a lazy producer.

#### Parameters

##### lazy

() => [`FrameErrorEvent`](Interface.FrameErrorEvent)

#### Returns

`void`

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrameErrorLazy`](Class.AbstractProtocolLayer#onframeerrorlazy)

***

### onFrameLazy?

> `optional` **onFrameLazy?**: (`lazy`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:52](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/abstract-protocol-layer.ts#L52)

Callback invoked when a complete, valid frame is decoded. Receives a lazy producer.

#### Parameters

##### lazy

() => [`ModbusFrame`](TypeAlias.ModbusFrame)

#### Returns

`void`

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrameLazy`](Class.AbstractProtocolLayer#onframelazy)

***

### onTransactionId?

> `optional` **onTransactionId?**: (`transactionId`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:79](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/abstract-protocol-layer.ts#L79)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onTransactionId`](Class.AbstractProtocolLayer#ontransactionid)

***

### PROTOCOL

> `readonly` **PROTOCOL**: `"ASCII"`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:108](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/ascii-protocol-layer.ts#L108)

Always `'ASCII'` for this implementation.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`PROTOCOL`](Class.AbstractProtocolLayer#protocol)

***

### ROLE

> `readonly` **ROLE**: `"MASTER"` | `"SLAVE"`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:110](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/ascii-protocol-layer.ts#L110)

Role of the owning stack — `'MASTER'` or `'SLAVE'`.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`ROLE`](Class.AbstractProtocolLayer#role)

## Methods

### addCustomFunctionCode()

> **addCustomFunctionCode**(`cfc`): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:97](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/abstract-protocol-layer.ts#L97)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`addCustomFunctionCode`](Class.AbstractProtocolLayer#addcustomfunctioncode)

***

### decode()

> **decode**(`data`): `void`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:161](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/ascii-protocol-layer.ts#L161)

Decode incoming ASCII bytes into ADU `frame` events.

#### Parameters

##### data

`Buffer`

Raw bytes received from the transport. Must not be modified.

#### Returns

`void`

`void`.

#### Note

Hot Path: Strictly Inline. Do not refactor into sub-routines.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`decode`](Class.AbstractProtocolLayer#decode)

***

### encode()

> **encode**(`unit`, `fc`, `data`, `transaction?`): `Buffer`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:423](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/ascii-protocol-layer.ts#L423)

Encode a unit/FC/payload tuple into a complete Modbus ASCII frame.

#### Parameters

##### unit

`number`

Unit / slave address byte (0..247).

##### fc

`number`

Modbus function code byte (0..255).

##### data

`Buffer`

PDU payload bytes (length 0..253).

##### transaction?

`number`

Ignored by ASCII; present only for signature compatibility.

#### Returns

`Buffer`

The framed ASCII buffer (`:` + uppercase hex body + LRC + `\r\n`).

#### Note

Hot Path: Strictly Inline. Do not refactor into sub-routines.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`encode`](Class.AbstractProtocolLayer#encode)

***

### flush()

> **flush**(): `void`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:146](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/ascii-protocol-layer.ts#L146)

Reset the framing FSM to its `idle` state and discard any partial frame.

#### Returns

`void`

`void`.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`flush`](Class.AbstractProtocolLayer#flush)

***

### removeCustomFunctionCode()

> **removeCustomFunctionCode**(`fc`): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:112](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/abstract-protocol-layer.ts#L112)

Remove a previously registered custom function code.

#### Parameters

##### fc

`number`

Function code byte (0..255) to deregister.

#### Returns

`void`

`void`.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`removeCustomFunctionCode`](Class.AbstractProtocolLayer#removecustomfunctioncode)
