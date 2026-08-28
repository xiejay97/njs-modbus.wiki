# Interface: ModbusUnitModel

Defined in: [src/slave/types.ts:68](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L68)

Unit model contract implemented by user code and registered with
[ModbusSlave.addUnit](Class.ModbusSlave#addunit).

Each property is an optional handler for one Modbus function code. The
slave dispatcher validates the request shape, invokes the matching handler,
and encodes the response. Handlers should follow the callback convention
`[errorCode, data]` (or just `errorCode` for void payloads).

## Properties

### diagnosticsReturnQueryData?

> `optional` **diagnosticsReturnQueryData?**: (`data`, `callback`) => `void`

Defined in: [src/slave/types.ts:195](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L195)

FC 8 / Sub-function 0x0000 — Diagnostics: Return Query Data.

The handler receives the 16-bit diagnostic data from the request and may
inspect, log, or reject it; the response is always the original request PDU
echoed verbatim.

#### Parameters

##### data

`number`

16-bit diagnostic data value from the request (0..0xFFFF).

##### callback

(`errorCode`) => `void`

Invoked with `[null]` on success or `[errorCode]` on failure.

#### Returns

`void`

***

### maskWriteRegister?

> `optional` **maskWriteRegister?**: (`address`, `andMask`, `orMask`, `callback`) => `void`

Defined in: [src/slave/types.ts:181](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L181)

FC 22 — Mask Write Register.

#### Parameters

##### address

`number`

Zero-based register address (0..0xFFFF).

##### andMask

`number`

16-bit AND mask (0..0xFFFF).

##### orMask

`number`

16-bit OR mask (0..0xFFFF).

##### callback

(`errorCode`) => `void`

Invoked with `[null]` on success or `[errorCode]` on failure.

#### Returns

`void`

***

### readCoils?

> `optional` **readCoils?**: (`address`, `length`, `callback`) => `void`

Defined in: [src/slave/types.ts:104](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L104)

FC 1 — Read Coils.

#### Parameters

##### address

`number`

Zero-based coil starting address (0..0xFFFF).

##### length

`number`

Number of coils to read (1..2000).

##### callback

(...`args`) => `void`

Invoked with `[null, values]` on success or
`[errorCode, undefined]` on failure; `values` may be any `ArrayLike<0 | 1>`
(e.g. `number[]`), where each element represents OFF (`0`) or ON (`1`).

#### Returns

`void`

***

### readDeviceIdentification?

> `optional` **readDeviceIdentification?**: (`callback`) => `void`

Defined in: [src/slave/types.ts:215](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L215)

FC 43 / MEI 14 — Read Device Identification.

Return the slave's TLV identification table keyed by object id (0..255).
Object ids 0x07..0x7F are reserved by the spec and rejected by the
dispatcher with `SERVER_DEVICE_FAILURE`.

#### Parameters

##### callback

(...`args`) => `void`

Invoked with `[null, objects]` on success or
`[errorCode, undefined]` on failure.

#### Returns

`void`

***

### readDiscreteInputs?

> `optional` **readDiscreteInputs?**: (`address`, `length`, `callback`) => `void`

Defined in: [src/slave/types.ts:89](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L89)

FC 2 — Read Discrete Inputs.

#### Parameters

##### address

`number`

Zero-based input starting address (0..0xFFFF).

##### length

`number`

Number of inputs to read (1..2000).

##### callback

(...`args`) => `void`

Invoked with `[null, values]` on success or
`[errorCode, undefined]` on failure; `values` may be any `ArrayLike<0 | 1>`
(e.g. `number[]`), where each element represents OFF (`0`) or ON (`1`).

#### Returns

`void`

***

### readHoldingRegisters?

> `optional` **readHoldingRegisters?**: (`address`, `length`, `callback`) => `void`

Defined in: [src/slave/types.ts:152](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L152)

FC 3 — Read Holding Registers.

#### Parameters

##### address

`number`

Zero-based register starting address (0..0xFFFF).

##### length

`number`

Number of registers to read (1..125).

##### callback

(...`args`) => `void`

Invoked with `[null, values]` on success or
`[errorCode, undefined]` on failure; `values` may be any `ArrayLike<number>`
of 16-bit words (e.g. `number[]`, `Uint16Array`, `Buffer`).

#### Returns

`void`

***

### readInputRegisters?

> `optional` **readInputRegisters?**: (`address`, `length`, `callback`) => `void`

Defined in: [src/slave/types.ts:137](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L137)

FC 4 — Read Input Registers.

#### Parameters

##### address

`number`

Zero-based register starting address (0..0xFFFF).

##### length

`number`

Number of registers to read (1..125).

##### callback

(...`args`) => `void`

Invoked with `[null, values]` on success or
`[errorCode, undefined]` on failure; `values` may be any `ArrayLike<number>`
of 16-bit words (e.g. `number[]`, `Uint16Array`, `Buffer`).

#### Returns

`void`

***

### reportServerId?

> `optional` **reportServerId?**: (`callback`) => `void`

Defined in: [src/slave/types.ts:203](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L203)

FC 17 — Report Server ID.

#### Parameters

##### callback

(...`args`) => `void`

Invoked with `[null, serverId]` on success or
`[errorCode, undefined]` on failure.

#### Returns

`void`

***

### unit?

> `optional` **unit?**: `number`

Defined in: [src/slave/types.ts:76](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L76)

Unit identifier this model claims.

Valid range is `1..247` per the Modbus spec; `0` is reserved for broadcast.
Defaults to `1` when omitted; pass an explicit value when a single slave
instance hosts multiple unit IDs.

***

### writeMultipleCoils?

> `optional` **writeMultipleCoils?**: (`address`, `value`, `callback`) => `void`

Defined in: [src/slave/types.ts:122](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L122)

FC 15 — Write Multiple Coils.

#### Parameters

##### address

`number`

Zero-based coil starting address (0..0xFFFF).

##### value

(`0` | `1`)\[]

Coil states — array of `0` (OFF) or `1` (ON), length 1..1968.

##### callback

(`errorCode`) => `void`

Invoked with `[null]` on success or `[errorCode]` on failure.

#### Returns

`void`

***

### writeMultipleRegisters?

> `optional` **writeMultipleRegisters?**: (`address`, `value`, `callback`) => `void`

Defined in: [src/slave/types.ts:171](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L171)

FC 16 — Write Multiple Registers.

#### Parameters

##### address

`number`

Zero-based register starting address (0..0xFFFF).

##### value

`number`\[]

Register values to write as a `number[]` of 16-bit words,
length 1..123.

##### callback

(`errorCode`) => `void`

Invoked with `[null]` on success or `[errorCode]` on failure.

#### Returns

`void`

***

### writeSingleCoil?

> `optional` **writeSingleCoil?**: (`address`, `value`, `callback`) => `void`

Defined in: [src/slave/types.ts:113](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L113)

FC 5 — Write Single Coil.

#### Parameters

##### address

`number`

Zero-based coil address (0..0xFFFF).

##### value

`0` | `1`

Coil state — `0` (OFF) or `1` (ON).

##### callback

(`errorCode`) => `void`

Invoked with `[null]` on success or `[errorCode]` on failure.

#### Returns

`void`

***

### writeSingleRegister?

> `optional` **writeSingleRegister?**: (`address`, `value`, `callback`) => `void`

Defined in: [src/slave/types.ts:161](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L161)

FC 6 — Write Single Register.

#### Parameters

##### address

`number`

Zero-based register address (0..0xFFFF).

##### value

`number`

Big-endian 16-bit value to write (0..0xFFFF).

##### callback

(`errorCode`) => `void`

Invoked with `[null]` on success or `[errorCode]` on failure.

#### Returns

`void`
