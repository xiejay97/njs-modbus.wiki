# Class: TcpProtocolLayer

Defined in: [src/layers/protocol/tcp-protocol-layer.ts:33](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/tcp-protocol-layer.ts#L33)

Modbus TCP/IP protocol framing layer.

Handles the 7-byte MBAP header (transaction identifier, protocol ID `0x0000`,
length, unit ID) followed by the PDU. Frames are parsed from arbitrary byte
chunks, including fragmented or coalesced TCP reads, using a flat residual
buffer.

## Extends

*   [`AbstractProtocolLayer`](Class.AbstractProtocolLayer)

## Constructors

### Constructor

> **new TcpProtocolLayer**(`role`): `TcpProtocolLayer`

Defined in: [src/layers/protocol/tcp-protocol-layer.ts:47](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/tcp-protocol-layer.ts#L47)

#### Parameters

##### role

`"MASTER"` | `"SLAVE"`

`'MASTER'` for request issuance / response decoding,
`'SLAVE'` for request decoding / response issuance.

#### Returns

`TcpProtocolLayer`

A new TcpProtocolLayer instance.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`constructor`](Class.AbstractProtocolLayer#constructor)

## Properties

### customFunctionCodes

> **customFunctionCodes**: ([`CustomFunctionCode`](Interface.CustomFunctionCode) | `undefined`)\[]

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:65](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/abstract-protocol-layer.ts#L65)

Registry of custom function codes for variable-length frame prediction.

Indexed by function-code byte (`0..255`); empty slots are `undefined`.
Concrete layers (especially RTU) use this array to decide how many bytes to
expect before declaring a frame complete.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`customFunctionCodes`](Class.AbstractProtocolLayer#customfunctioncodes)

***

### onFrame?

> `optional` **onFrame?**: (`frame`) => `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:50](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/abstract-protocol-layer.ts#L50)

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

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:54](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/abstract-protocol-layer.ts#L54)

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

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:56](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/abstract-protocol-layer.ts#L56)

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

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:52](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/abstract-protocol-layer.ts#L52)

Callback invoked when a complete, valid frame is decoded. Receives a lazy producer.

#### Parameters

##### lazy

() => [`ModbusFrame`](TypeAlias.ModbusFrame)

#### Returns

`void`

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrameLazy`](Class.AbstractProtocolLayer#onframelazy)

***

### PROTOCOL

> `readonly` **PROTOCOL**: `"TCP"`

Defined in: [src/layers/protocol/tcp-protocol-layer.ts:35](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/tcp-protocol-layer.ts#L35)

Always `'TCP'` for this implementation.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`PROTOCOL`](Class.AbstractProtocolLayer#protocol)

***

### ROLE

> `readonly` **ROLE**: `"MASTER"` | `"SLAVE"`

Defined in: [src/layers/protocol/tcp-protocol-layer.ts:37](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/tcp-protocol-layer.ts#L37)

Role of the owning stack — `'MASTER'` or `'SLAVE'`.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`ROLE`](Class.AbstractProtocolLayer#role)

## Methods

### addCustomFunctionCode()

> **addCustomFunctionCode**(`cfc`): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:74](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/abstract-protocol-layer.ts#L74)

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

Defined in: [src/layers/protocol/tcp-protocol-layer.ts:69](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/tcp-protocol-layer.ts#L69)

Decode incoming TCP bytes into ADU `frame` events.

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

> **encode**(`unit`, `fc`, `data`, `transaction`): `Buffer`

Defined in: [src/layers/protocol/tcp-protocol-layer.ts:339](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/tcp-protocol-layer.ts#L339)

Encode a unit/FC/payload tuple into a complete Modbus TCP frame.

#### Parameters

##### unit

`number`

Unit / slave address byte (0..247).

##### fc

`number`

Modbus function code byte (0..255).

##### data

`Buffer`

PDU payload bytes (length 0..253; caller must respect the
253-byte PDU ceiling, as this routine allocates `data.length + 8` bytes
without a runtime ceiling check).

##### transaction

`number`

16-bit TCP transaction identifier (big-endian on the
wire). The caller supplies and tracks transaction IDs; this layer does not
maintain an internal counter.

#### Returns

`Buffer`

The framed TCP buffer (length `8 + data.length`).

#### Note

Hot Path: Strictly Inline. Do not refactor into sub-routines.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`encode`](Class.AbstractProtocolLayer#encode)

***

### flush()

> **flush**(): `void`

Defined in: [src/layers/protocol/tcp-protocol-layer.ts:58](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/tcp-protocol-layer.ts#L58)

Reset the framing FSM — drop residual bytes.

#### Returns

`void`

`void`.

#### Overrides

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`flush`](Class.AbstractProtocolLayer#flush)

***

### removeCustomFunctionCode()

> **removeCustomFunctionCode**(`fc`): `void`

Defined in: [src/layers/protocol/abstract-protocol-layer.ts:89](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/layers/protocol/abstract-protocol-layer.ts#L89)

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
