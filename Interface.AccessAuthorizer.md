# Interface: AccessAuthorizer

Defined in: [src/types.ts:231](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/types.ts#L231)

Optional access-control policy evaluated by the master before a request
enters the queue and by the slave before a request is dispatched to a
unit handler.

Each hook may return synchronously or asynchronously:

*   `true` — allow the operation.
*   `false` — deny with [UnauthorizedAccessError](Class.UnauthorizedAccessError).
*   [ErrorCode](Enumeration.ErrorCode) — deny and surface as a typed [ModbusError](Class.ModbusError).

Omit a hook to disable that gate.

## Examples

**Synchronous unit whitelist.**

```ts
{ checkUnit: (unit) => unit === 1 }
```

**Asynchronous authorization against an external directory.**

```ts
{
  checkUnit: async (unit) => {
    const allowed = await policyService.isUnitAllowed(unit);
    return allowed;
  },
}
```

**Returning a typed Modbus exception code.**

```ts
{ checkRuntime: () => ErrorCode.SERVER_DEVICE_BUSY }
```

## Properties

### checkAddress?

> `optional` **checkAddress?**: (`unit`, `table`, `addressRange`) => `boolean` | [`ErrorCode`](Enumeration.ErrorCode) | `Promise`\<boolean | ErrorCode>

Defined in: [src/types.ts:251](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/types.ts#L251)

Authorize the address range touched by the request.

Only invoked for standard function codes and for custom function codes
that declare [CustomFunctionCode.requestAddressRange](Interface.CustomFunctionCode#requestaddressrange).

#### Parameters

##### unit

`number`

Unit / slave address byte (0..247, inclusive).

##### table

`"discreteInputs"` | `"coils"` | `"inputRegisters"` | `"holdingRegisters"`

Modbus table being accessed.

##### addressRange

\[`number`, `number`]

Inclusive zero-based `[startAddress, endAddress]` pair.

#### Returns

`boolean` | [`ErrorCode`](Enumeration.ErrorCode) | `Promise`\<boolean | ErrorCode>

`true`, `false`, or an [ErrorCode](Enumeration.ErrorCode).

***

### checkRuntime?

> `optional` **checkRuntime?**: (`unit`, `fc`, `data`) => `boolean` | [`ErrorCode`](Enumeration.ErrorCode) | `Promise`\<boolean | ErrorCode>

Defined in: [src/types.ts:268](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/types.ts#L268)

Last-chance runtime authorization evaluated immediately before wire I/O.

On the master this runs after the queue drains; on the slave it runs
after the unit handler produces a successful response.

#### Parameters

##### unit

`number`

Unit / slave address byte (0..247, inclusive).

##### fc

`number`

Function code byte (0..255).

##### data

`Buffer`

PDU payload bytes (length 0..253).

#### Returns

`boolean` | [`ErrorCode`](Enumeration.ErrorCode) | `Promise`\<boolean | ErrorCode>

`true`, `false`, or an [ErrorCode](Enumeration.ErrorCode).

***

### checkUnit?

> `optional` **checkUnit?**: (`unit`) => `boolean` | [`ErrorCode`](Enumeration.ErrorCode) | `Promise`\<boolean | ErrorCode>

Defined in: [src/types.ts:238](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/types.ts#L238)

Authorize the target unit / slave address.

#### Parameters

##### unit

`number`

Unit / slave address byte (0..247, inclusive).

#### Returns

`boolean` | [`ErrorCode`](Enumeration.ErrorCode) | `Promise`\<boolean | ErrorCode>

`true`, `false`, or an [ErrorCode](Enumeration.ErrorCode).
