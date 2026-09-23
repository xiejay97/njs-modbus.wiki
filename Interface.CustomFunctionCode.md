# Interface: CustomFunctionCode

Defined in: [src/types.ts:161](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/types.ts#L161)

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

Defined in: [src/types.ts:165](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/types.ts#L165)

Function code byte (0..255, excluding 0x80 exception bit).

***

### requestAddressRange?

> `optional` **requestAddressRange?**: (`unit`, `fc`, `data`) => `object`

Defined in: [src/types.ts:185](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/types.ts#L185)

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

Defined in: [src/types.ts:199](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/types.ts#L199)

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
