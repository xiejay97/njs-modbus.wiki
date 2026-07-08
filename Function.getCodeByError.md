# Function: getCodeByError()

> **getCodeByError**(`err`): [`ErrorCode`](Enumeration.ErrorCode)

Defined in: [src/error-code.ts:131](https://github.com/xiejay97/njs-modbus/blob/2d71b71e9af894782e9304983d8eddf4daa9501a/src/error-code.ts#L131)

Map an arbitrary `Error` back to a Modbus exception code for transport on
the wire. Used by the slave dispatch path when a user handler throws.

Recognises `ModbusError` instances by `name === 'ModbusError'` and a valid
`code`. If the code is missing or invalid, or if the error has been rebuilt
by structured cloning (which drops custom own properties such as `code` and
resets `name` to `'Error'`), the function falls back to matching the
spec-defined message text via [getErrorCodeByMessage](Function.getErrorCodeByMessage). Everything else
is normalized to `SERVER_DEVICE_FAILURE` (0x04), the spec-defined catch-all
for internal slave failures.

## Parameters

### err

`Error`

Error thrown by user code (or surfaced by the runtime).

## Returns

[`ErrorCode`](Enumeration.ErrorCode)

A wire-encodable [ErrorCode](Enumeration.ErrorCode); never throws.
