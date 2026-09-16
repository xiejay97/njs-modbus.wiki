# Function: getCodeByError()

> **getCodeByError**(`err`): [`ErrorCode`](Enumeration.ErrorCode)

Defined in: [src/error-code.ts:137](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/error-code.ts#L137)

Map an arbitrary `Error` back to a Modbus exception code for transport on
the wire. Not called by the built-in dispatch paths — slave unit handlers
report plain [ErrorCode](Enumeration.ErrorCode) values via callback — so this is a standalone
utility for userland gateways / proxies / middleware that hold an `Error`
and need the closest wire-encodable code.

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
