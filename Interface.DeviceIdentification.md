# Interface: DeviceIdentification

Defined in: [src/types.ts:92](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/types.ts#L92)

Parsed FC 43 / MEI 14 (`READ_DEVICE_IDENTIFICATION`, V1.1b3 §6.21)
response — the decode target of the master's `readDeviceIdentification`.

Each entry in `objects` is a TLV (id, length-prefixed string) tuple decoded
from the wire; when the cumulative payload would exceed the 253-byte PDU
limit the slave fragments its response and sets `moreFollows`, with
`nextObjectId` carrying the id to continue from.

## Properties

### conformityLevel

> **conformityLevel**: `number`

Defined in: [src/types.ts:101](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/types.ts#L101)

Conformity level reported back to the master (0x81/0x82/0x83).

***

### moreFollows

> **moreFollows**: `boolean`

Defined in: [src/types.ts:106](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/types.ts#L106)

`true` when the response is fragmented and more objects follow.

***

### nextObjectId

> **nextObjectId**: `number`

Defined in: [src/types.ts:111](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/types.ts#L111)

Next object id to query when `moreFollows` is set; 0 when terminated.

***

### objects

> **objects**: `object`\[]

Defined in: [src/types.ts:116](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/types.ts#L116)

TLV objects to return; each `value` is encoded as ASCII bytes.

#### id

> **id**: `number`

#### value

> **value**: `string`

***

### readDeviceIDCode

> **readDeviceIDCode**: `number`

Defined in: [src/types.ts:96](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/types.ts#L96)

Echoed Read Device ID code (1..4); see `ReadDeviceIDCode`.
