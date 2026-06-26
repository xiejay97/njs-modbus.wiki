# Interface: ModbusResponse\<T>

Defined in: [src/master/master.ts:86](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/master/master.ts#L86)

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

Defined in: [src/master/master.ts:91](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/master/master.ts#L91)

***

### data

> **data**: `T`

Defined in: [src/master/master.ts:90](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/master/master.ts#L90)

***

### fc

> **fc**: `number`

Defined in: [src/master/master.ts:89](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/master/master.ts#L89)

***

### transaction?

> `optional` **transaction?**: `number`

Defined in: [src/master/master.ts:87](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/master/master.ts#L87)

***

### unit

> **unit**: `number`

Defined in: [src/master/master.ts:88](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/master/master.ts#L88)
