# Interface: ModbusResponse\<T>

Defined in: [src/master/master.ts:105](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L105)

Resolved response from a Modbus slave / server.

`transaction` is only present for Modbus TCP (MBAP transaction id); it is
omitted for RTU and ASCII transports. `buffer` is the raw on-wire ADU that
produced this response — useful for audit logs or replay debugging.

## Type Parameters

### T

`T`

Type of the decoded payload (`Uint8Array` for bit reads,
`Uint16Array` for register reads, `number` for single-value writes, etc.).

## Properties

### buffer

> **buffer**: `Buffer`

Defined in: [src/master/master.ts:110](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L110)

***

### data

> **data**: `T`

Defined in: [src/master/master.ts:109](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L109)

***

### fc

> **fc**: `number`

Defined in: [src/master/master.ts:108](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L108)

***

### transaction?

> `optional` **transaction?**: `number`

Defined in: [src/master/master.ts:106](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L106)

***

### unit

> **unit**: `number`

Defined in: [src/master/master.ts:107](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L107)
