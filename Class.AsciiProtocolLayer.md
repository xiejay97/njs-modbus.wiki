# Class: AsciiProtocolLayer

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:91](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/ascii-protocol-layer.ts#L91)

Modbus ASCII protocol framing layer.

Frames begin with a colon (`:`), carry two hex characters per byte, and end
with `\r\n`. An LRC sum-of-bytes checksum immediately precedes the CRLF. The
layer parses frames from arbitrary byte chunks using a small FSM and supports
strict uppercase hex or lenient lowercase hex.

## Extends

*   [`AbstractProtocolLayer`](Class.AbstractProtocolLayer)

## Constructors

### Constructor

> **new AsciiProtocolLayer**(`role`, `options?`): `AsciiProtocolLayer`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:110](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/ascii-protocol-layer.ts#L110)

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

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:59](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/abstract-protocol-layer.ts#L59)

Registry of custom function codes for variable-length frame prediction.

Indexed by function-code byte (`0..255`); empty slots are `undefined`.
Concrete layers (especially RTU) use this array to decide how many bytes to
expect before declaring a frame complete.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`customFunctionCodes`](Class.AbstractProtocolLayer#customfunctioncodes)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrame`](Class.AbstractProtocolLayer#onframe)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrameError`](Class.AbstractProtocolLayer#onframeerror)

***

### PROTOCOL

> `readonly` **PROTOCOL**: `"ASCII"`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:93](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/ascii-protocol-layer.ts#L93)

Always `'ASCII'` for this implementation.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`PROTOCOL`](Class.AbstractProtocolLayer#protocol)

***

### ROLE

> `readonly` **ROLE**: `"MASTER"` | `"SLAVE"`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:95](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/ascii-protocol-layer.ts#L95)

Role of the owning stack — `'MASTER'` or `'SLAVE'`.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`ROLE`](Class.AbstractProtocolLayer#role)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`addCustomFunctionCode`](Class.AbstractProtocolLayer#addcustomfunctioncode)

***

### decode()

> **decode**(`data`): `void`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:137](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/ascii-protocol-layer.ts#L137)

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

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:353](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/ascii-protocol-layer.ts#L353)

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

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:124](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/layers/protocol/ascii-protocol-layer.ts#L124)

Reset the framing FSM to its `idle` state and discard any partial frame.

#### Returns

`void`

`void`.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`flush`](Class.AbstractProtocolLayer#flush)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`removeCustomFunctionCode`](Class.AbstractProtocolLayer#removecustomfunctioncode)
