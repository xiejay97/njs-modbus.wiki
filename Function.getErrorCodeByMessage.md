# Function: getErrorCodeByMessage()

> **getErrorCodeByMessage**(`message`): [`ErrorCode`](Enumeration.ErrorCode) | `undefined`

Defined in: [src/error-code.ts:115](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/error-code.ts#L115)

Look up a Modbus exception code from its spec-defined English message text.

This is useful when an error has crossed a realm or structured-clone boundary
and lost its typed `code` property: the clone preserves `message` but rebuilds
the object as a plain `Error` with `name === 'Error'`. Custom messages set on
a [ModbusError](Class.ModbusError) constructor will not be present in the lookup table and
therefore return `undefined`.

## Parameters

### message

`string`

Error message to resolve; matched exactly against the spec labels.

## Returns

[`ErrorCode`](Enumeration.ErrorCode) | `undefined`

The matching [ErrorCode](Enumeration.ErrorCode), or `undefined` if the message is not
a recognised spec label.
