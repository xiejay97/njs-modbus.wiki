# Function: getErrorByCode()

> **getErrorByCode**(`code`): [`ModbusError`](Class.ModbusError)

Defined in: [src/error-code.ts:98](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/error-code.ts#L98)

Construct a [ModbusError](Class.ModbusError) from a wire-level exception code.

## Parameters

### code

[`ErrorCode`](Enumeration.ErrorCode)

Modbus exception code byte (0x01..0x0B per V1.1b3 §7).

## Returns

[`ModbusError`](Class.ModbusError)

Newly allocated `ModbusError` with the spec-defined message.
