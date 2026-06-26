# Enumeration: ErrorCode

Defined in: [src/error-code.ts:23](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L23)

Modbus protocol exception codes (V1.1b3 §7).

The wire-byte appears immediately after a function code with the exception
bit (0x80) set. Values are sparse on purpose — 0x00, 0x07, 0x09 and gaps
above 0x0B are reserved by the spec and must not be used by custom slaves.

## Enumeration Members

### ACKNOWLEDGE

> **ACKNOWLEDGE**: `5`

Defined in: [src/error-code.ts:33](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L33)

Slave has accepted the request and is processing it, but this will take time.

***

### GATEWAY\_PATH\_UNAVAILABLE

> **GATEWAY\_PATH\_UNAVAILABLE**: `10`

Defined in: [src/error-code.ts:39](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L39)

Gateway could not allocate an internal communication path to the target device.

***

### GATEWAY\_TARGET\_DEVICE\_FAILED\_TO\_RESPOND

> **GATEWAY\_TARGET\_DEVICE\_FAILED\_TO\_RESPOND**: `11`

Defined in: [src/error-code.ts:41](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L41)

No response was received from the target device behind the gateway.

***

### ILLEGAL\_DATA\_ADDRESS

> **ILLEGAL\_DATA\_ADDRESS**: `2`

Defined in: [src/error-code.ts:27](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L27)

Data address in the request is not allowed on this slave.

***

### ILLEGAL\_DATA\_VALUE

> **ILLEGAL\_DATA\_VALUE**: `3`

Defined in: [src/error-code.ts:29](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L29)

Value in the request data field is not allowed for this function.

***

### ILLEGAL\_FUNCTION

> **ILLEGAL\_FUNCTION**: `1`

Defined in: [src/error-code.ts:25](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L25)

Function code received in the request is not supported.

***

### MEMORY\_PARITY\_ERROR

> **MEMORY\_PARITY\_ERROR**: `8`

Defined in: [src/error-code.ts:37](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L37)

Slave parity error in memory or associated device.

***

### SERVER\_DEVICE\_BUSY

> **SERVER\_DEVICE\_BUSY**: `6`

Defined in: [src/error-code.ts:35](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L35)

Slave is engaged in processing a long-duration program command.

***

### SERVER\_DEVICE\_FAILURE

> **SERVER\_DEVICE\_FAILURE**: `4`

Defined in: [src/error-code.ts:31](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L31)

An unrecoverable error occurred while the slave was processing the request.
