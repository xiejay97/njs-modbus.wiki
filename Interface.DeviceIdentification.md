# Interface: DeviceIdentification

Defined in: [src/types.ts:92](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/types.ts#L92)

Slave-side configuration block used to answer FC 43 / MEI 14
(`READ_DEVICE_IDENTIFICATION`, V1.1b3 §6.21).

Each entry in `objects` represents a TLV (id, length-prefixed string) tuple
on the wire; the framing layer fragments the response when the cumulative
payload would exceed the 253-byte PDU limit and toggles `moreFollows`
accordingly.

## Properties

### conformityLevel

> **conformityLevel**: `number`

Defined in: [src/types.ts:101](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/types.ts#L101)

Conformity level reported back to the master (0x81/0x82/0x83).

***

### moreFollows

> **moreFollows**: `boolean`

Defined in: [src/types.ts:106](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/types.ts#L106)

`true` when the response is fragmented and more objects follow.

***

### nextObjectId

> **nextObjectId**: `number`

Defined in: [src/types.ts:111](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/types.ts#L111)

Next object id to query when `moreFollows` is set; 0 when terminated.

***

### objects

> **objects**: `object`\[]

Defined in: [src/types.ts:116](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/types.ts#L116)

TLV objects to return; each `value` is encoded as ASCII bytes.

#### id

> **id**: `number`

#### value

> **value**: `string`

***

### readDeviceIDCode

> **readDeviceIDCode**: `number`

Defined in: [src/types.ts:96](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/types.ts#L96)

Echoed Read Device ID code (1..4); see `ReadDeviceIDCode`.
