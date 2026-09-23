# Function: getErrorByCode()

> **getErrorByCode**(`code`): [`ModbusError`](Class.ModbusError)

Defined in: [src/error-code.ts:98](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/error-code.ts#L98)

Construct a [ModbusError](Class.ModbusError) from a wire-level exception code.

## Parameters

### code

[`ErrorCode`](Enumeration.ErrorCode)

Modbus exception code byte (0x01..0x0B per V1.1b3 §7).

## Returns

[`ModbusError`](Class.ModbusError)

Newly allocated `ModbusError` with the spec-defined message.
