# Function: getErrorByCode()

> **getErrorByCode**(`code`): [`ModbusError`](Class.ModbusError)

Defined in: [src/error-code.ts:88](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/error-code.ts#L88)

Construct a [ModbusError](Class.ModbusError) from a wire-level exception code.

## Parameters

### code

[`ErrorCode`](Enumeration.ErrorCode)

Modbus exception code byte (0x01..0x0B per V1.1b3 §7).

## Returns

[`ModbusError`](Class.ModbusError)

Newly allocated `ModbusError` with the spec-defined message.
