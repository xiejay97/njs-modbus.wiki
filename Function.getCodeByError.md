# Function: getCodeByError()

> **getCodeByError**(`err`): [`ErrorCode`](Enumeration.ErrorCode)

Defined in: [src/error-code.ts:103](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/error-code.ts#L103)

Map an arbitrary `Error` back to a Modbus exception code for transport on
the wire. Used by the slave dispatch path when a user handler throws.

Recognises `ModbusError` instances by `name === 'ModbusError'` and a valid
`code`; everything else is normalized to `SERVER_DEVICE_FAILURE` (0x04),
the spec-defined catch-all for internal slave failures.

## Parameters

### err

`Error`

Error thrown by user code (or surfaced by the runtime).

## Returns

[`ErrorCode`](Enumeration.ErrorCode)

A wire-encodable [ErrorCode](Enumeration.ErrorCode); never throws.
