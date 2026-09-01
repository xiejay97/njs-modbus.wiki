# Interface: CustomFunctionCode

Defined in: [src/types.ts:158](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/types.ts#L158)

Defines a non-standard / user-defined Modbus function code.

Registration paths:

*   `RtuProtocolLayer.addCustomFunctionCode(cfc)` — framing only.
*   `ModbusSlave.addCustomFunctionCode(cfc, response)` — framing + slave-side dispatch.
*   `ModbusMaster.addCustomFunctionCode(cfc)` + `ModbusMaster.sendCustomFC(...)` — framing + request issuance.

RTU registrations must additionally provide a `determineFrameLength`
callback — required through the conditional registration signatures, not
part of this base interface — declaring how to derive the total RTU frame
length (unit byte + FC + payload + 2-byte CRC) from leading bytes, so the
framing FSM can advance without a sliding-window CRC fallback. Its return
protocol: `0` = need more bytes before the length can be decided,
`-1` = the length cannot be determined, a positive integer (>= 4, <= 256)
\= the total frame length.

## Properties

### fc

> **fc**: `number`

Defined in: [src/types.ts:162](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/types.ts#L162)

Function code byte (0..255, excluding 0x80 exception bit).

***

### requestAddressRange?

> `optional` **requestAddressRange?**: (`unit`, `fc`, `data`) => `object`

Defined in: [src/types.ts:182](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/types.ts#L182)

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

Defined in: [src/types.ts:196](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/types.ts#L196)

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
