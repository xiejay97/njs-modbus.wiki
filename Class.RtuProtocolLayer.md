# Class: RtuProtocolLayer

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:133](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L133)

Modbus RTU protocol framing layer.

Parses binary RTU frames (unit + FC + PDU + CRC16) from arbitrary byte chunks,
validates CRC16, and optionally enforces Modbus V1.02 t1.5 / t3.5 timing using
a single t3.5 `setTimeout` deadline plus inter-chunk timestamp comparison for
t1.5. Custom function codes can be registered so variable-length frames can be
predicted without a sliding-window CRC fallback.

## Extends

*   [`AbstractProtocolLayer`](Class.AbstractProtocolLayer)

## Constructors

### Constructor

> **new RtuProtocolLayer**(`role`, `options?`): `RtuProtocolLayer`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:206](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L206)

#### Parameters

##### role

`"MASTER"` | `"SLAVE"`

`'MASTER'` for request issuance / response decoding,
`'SLAVE'` for request decoding / response issuance.

##### options?

[`RtuProtocolLayerOptions`](Interface.RtuProtocolLayerOptions) = `{}`

RTU timing and strictness options.

#### Returns

`RtuProtocolLayer`

A new RtuProtocolLayer instance.

#### Throws

When `t3.5` is configured to be less than `t1.5`.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`constructor`](Class.AbstractProtocolLayer#constructor)

## Properties

### addCustomFunctionCode

> **addCustomFunctionCode**: (`cfc`) => `void`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:154](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L154)

Register a custom function code for RTU framing.

#### Parameters

##### cfc

[`CustomFunctionCode`](Interface.CustomFunctionCode) & `object`

Custom function code descriptor. Must include `determineFrameLength`
so the RTU framing layer can derive the total frame length
(unit + FC + PDU + 2-byte CRC) from the bytes received so far.

#### Returns

`void`

`void`.

#### Throws

When `cfc.fc` is not an integer in `0..255`.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`addCustomFunctionCode`](Class.AbstractProtocolLayer#addcustomfunctioncode)

***

### customFunctionCodes

> **customFunctionCodes**: ([`CustomFunctionCode`](Interface.CustomFunctionCode) & `object` | `undefined`)\[]

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:141](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L141)

Registry of RTU custom function codes.

Unlike the base [AbstractProtocolLayer.customFunctionCodes](Class.AbstractProtocolLayer#customfunctioncodes) array, each
entry must include a `determineFrameLength` callback so the framing layer can
predict the total frame length from leading bytes.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`customFunctionCodes`](Class.AbstractProtocolLayer#customfunctioncodes)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrame`](Class.AbstractProtocolLayer#onframe)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrameError`](Class.AbstractProtocolLayer#onframeerror)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrameErrorLazy`](Class.AbstractProtocolLayer#onframeerrorlazy)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onFrameLazy`](Class.AbstractProtocolLayer#onframelazy)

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

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`onTransactionId`](Class.AbstractProtocolLayer#ontransactionid)

***

### PROTOCOL

> `readonly` **PROTOCOL**: `"RTU"`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:180](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L180)

Always `'RTU'` for this implementation.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`PROTOCOL`](Class.AbstractProtocolLayer#protocol)

***

### removeCustomFunctionCode

> **removeCustomFunctionCode**: (`fc`) => `void`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:166](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L166)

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

***

### ROLE

> `readonly` **ROLE**: `"MASTER"` | `"SLAVE"`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:182](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L182)

Role of the owning stack — `'MASTER'` or `'SLAVE'`.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`ROLE`](Class.AbstractProtocolLayer#role)

## Methods

### decode()

> **decode**(`data`): `void`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:307](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L307)

Decode incoming RTU bytes into ADU `frame` events.

Incoming bus activity unconditionally cancels the pending t3.5 silence
deadline. The gap since the previous chunk is then compared against t3.5
(frame boundary) and, when configured, t1.5 (inter-character). The t3.5
deadline is re-armed at the end of the pass whenever residual bytes remain.
Frames are predicted from leading bytes using standard FC tables,
custom-function-code predictors, or the shared RTU predictor; only once the
full frame is available is the CRC16 validated. Frames that experience a
t1.5 gap may be discarded when strict timing is enabled.

#### Parameters

##### data

`Buffer`

Raw bytes received from the transport. Must not be modified.

#### Returns

`void`

`void`.

#### Note

Hot Path: Strictly Inline. Do not refactor into sub-routines.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`decode`](Class.AbstractProtocolLayer#decode)

***

### encode()

> **encode**(`unit`, `fc`, `data`, `transaction?`): `Buffer`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:707](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L707)

Encode a unit/FC/payload tuple into a complete Modbus RTU frame.

#### Parameters

##### unit

`number`

Unit / slave address byte (0..247).

##### fc

`number`

Modbus function code byte (0..255).

##### data

`Buffer`

PDU payload bytes (length 0..254).

##### transaction?

`number`

Ignored by RTU; present only for signature compatibility.

#### Returns

`Buffer`

The framed RTU buffer (length `4 + data.length`) with little-endian CRC16.

#### Note

Hot Path: Strictly Inline. Do not refactor into sub-routines.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`encode`](Class.AbstractProtocolLayer#encode)

***

### flush()

> **flush**(): `void`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:279](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/layers/protocol/rtu-protocol-layer.ts#L279)

Reset the framing FSM — drop residual bytes, expected-length pin, and
any pending silence safety timer. Used by the master/slave after
a transport hiccup to re-align with the next clean frame boundary.

#### Returns

`void`

`void`.

#### Inherited from

[`AbstractProtocolLayer`](Class.AbstractProtocolLayer).[`flush`](Class.AbstractProtocolLayer#flush)
