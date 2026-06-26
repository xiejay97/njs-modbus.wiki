# Interface: CustomFunctionCode

Defined in: [src/types.ts:157](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/types.ts#L157)

Defines a non-standard / user-defined Modbus function code.

Registration paths:

*   `RtuApplicationLayer.addCustomFunctionCode(cfc)` — framing only.
*   `ModbusSlave.addCustomFunctionCode(cfc)` — framing + slave-side dispatch via `handle`.
*   `ModbusMaster.addCustomFunctionCode(cfc)` + `ModbusMaster.sendCustomFC(...)` — framing + request issuance.

The two `predict*` callbacks declare how to derive the total RTU frame length
(PDU + 2-byte CRC) from leading bytes; they are required so the framing FSM
can advance without the deleted sliding-window CRC fallback.

Return `0` to signal "need more bytes before I can decide".
Return `-1` to signal "cannot determine the length".
Return a positive integer (>= 4, <= 256) for the total frame length.

## Properties

### fc

> **fc**: `number`

Defined in: [src/types.ts:161](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/types.ts#L161)

Function code byte (0..255, excluding 0x80 exception bit).

***

### requestAddressRange?

> `optional` **requestAddressRange?**: (`unit`, `fc`, `data`) => `object`

Defined in: [src/types.ts:181](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/types.ts#L181)

Optional address-range extractor for access-control gating.

#### Parameters

##### unit

`number`

Unit / slave address byte (0..247).

##### fc

`number`

Function code byte.

##### data

`Buffer`

PDU payload bytes (after the FC).

#### Returns

`object`

Address ranges touched by this request, keyed by table name.

##### coils?

> `optional` **coils?**: \[`number`, `number`]\[]

##### discreteInputs?

> `optional` **discreteInputs?**: \[`number`, `number`]\[]

##### holdingRegisters?

> `optional` **holdingRegisters?**: \[`number`, `number`]\[]

##### inputRegisters?

> `optional` **inputRegisters?**: \[`number`, `number`]\[]

#### Example

**Declare that a custom FC touches holding registers 0..N-1.**

```ts
{
  fc: 0x65,
  requestAddressRange: (_unit, _fc, data) => ({
    holdingRegisters: [[0, data.length - 1]],
  }),
}
```

***

### requestFingerprint?

> `optional` **requestFingerprint?**: (`unit`, `fc`, `data`) => `number`

Defined in: [src/types.ts:195](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/types.ts#L195)

Optional fingerprint extractor for deduplication queue strategy.

#### Parameters

##### unit

`number`

Unit / slave address byte (0..247).

##### fc

`number`

Function code byte.

##### data

`Buffer`

PDU payload bytes (after the FC).

#### Returns

`number`

32-bit unsigned fingerprint, or `null` to disable deduplication for this request.
