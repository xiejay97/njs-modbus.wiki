# Interface: DeviceIdentification

Defined in: [src/types.ts:95](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L95)

Parsed FC 43 / MEI 14 (`READ_DEVICE_IDENTIFICATION`, V1.1b3 §6.21)
response — the decode target of the master's `readDeviceIdentification`.

Each entry in `objects` is a TLV (id, length-prefixed string) tuple decoded
from the wire; when the cumulative payload would exceed the 253-byte PDU
limit the slave fragments its response and sets `moreFollows`, with
`nextObjectId` carrying the id to continue from.

## Properties

### conformityLevel

> **conformityLevel**: `number`

Defined in: [src/types.ts:104](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L104)

Conformity level reported back to the master (0x81/0x82/0x83).

***

### moreFollows

> **moreFollows**: `boolean`

Defined in: [src/types.ts:109](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L109)

`true` when the response is fragmented and more objects follow.

***

### nextObjectId

> **nextObjectId**: `number`

Defined in: [src/types.ts:114](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L114)

Next object id to query when `moreFollows` is set; 0 when terminated.

***

### objects

> **objects**: `object`\[]

Defined in: [src/types.ts:119](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L119)

TLV objects to return; each `value` is encoded as ASCII bytes.

#### id

> **id**: `number`

#### value

> **value**: `string`

***

### readDeviceIDCode

> **readDeviceIDCode**: `number`

Defined in: [src/types.ts:99](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L99)

Echoed Read Device ID code (1..4); see `ReadDeviceIDCode`.
