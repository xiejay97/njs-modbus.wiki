# Function: getErrorByCode()

> **getErrorByCode**(`code`): [`ModbusError`](Class.ModbusError)

Defined in: [src/error-code.ts:88](https://github.com/xiejay97/njs-modbus/blob/7dff9681f8e407dcc2c5508d6d67f5bce0088b2e/src/error-code.ts#L88)

Construct a [ModbusError](Class.ModbusError) from a wire-level exception code.

## Parameters

### code

[`ErrorCode`](Enumeration.ErrorCode)

Modbus exception code byte (0x01..0x0B per V1.1b3 §7).

## Returns

[`ModbusError`](Class.ModbusError)

Newly allocated `ModbusError` with the spec-defined message.
