# Function: getErrorByCode()

> **getErrorByCode**(`code`): [`ModbusError`](Class.ModbusError)

Defined in: [src/error-code.ts:98](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/error-code.ts#L98)

Construct a [ModbusError](Class.ModbusError) from a wire-level exception code.

## Parameters

### code

[`ErrorCode`](Enumeration.ErrorCode)

Modbus exception code byte (0x01..0x0B per V1.1b3 §7).

## Returns

[`ModbusError`](Class.ModbusError)

Newly allocated `ModbusError` with the spec-defined message.
