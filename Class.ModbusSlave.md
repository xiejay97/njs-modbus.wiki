# Class: ModbusSlave\<P>

Defined in: [src/slave/slave.ts:154](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L154)

Modbus slave / server orchestrator.

One instance owns:

1.  A single [AbstractProtocolLayer](Class.AbstractProtocolLayer) (RTU / TCP / ASCII codec) created
    at construction time.
2.  A single [AbstractPipelineAdapter](Interface.AbstractPipelineAdapter) supplied at construction time.
3.  A [ModbusQueueStrategy](TypeAlias.ModbusQueueStrategy) frame queue for non-concurrent modes.
4.  Per-unit write-range locking for concurrent TCP mode when
    `enableWriteRangeLock` is `true`.
5.  Typed access control, protocol, and pipeline fault events.

Register unit models with [addUnit](#addunit), install an optional
[AccessAuthorizer](Interface.AccessAuthorizer) with [setAccessAuthorizer](#setaccessauthorizer), and destroy with
[destroy](#destroy) when the transport closes.

## Extends

*   `CompactEventEmitter`<`ModbusSlaveEvents`>

## Type Parameters

### P

`P` *extends* `"TCP"` | `"RTU"` | `"ASCII"`

Transport protocol literal — `'TCP'`, `'RTU'`, or `'ASCII'`.

## Constructors

### Constructor

> **new ModbusSlave**<`P`>(`options`): `ModbusSlave`<`P`>

Defined in: [src/slave/slave.ts:189](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L189)

#### Parameters

##### options

[`ModbusSlaveOptions`](Interface.ModbusSlaveOptions)<`P`>

Construction options; `protocol` is mandatory,
`queueStrategy` defaults to `'drop-stale'`, and `enableWriteRangeLock`
defaults to `true`.

`queueStrategy: 'concurrent'` is restricted to TCP at the type level
only; there is no runtime guard. Pairing it with a non-TCP protocol by
bypassing the type system is unsupported — RTU/ASCII have no
transaction id, so concurrent dispatch would interleave frames on the
wire.

#### Returns

`ModbusSlave`<`P`>

#### Overrides

`CompactEventEmitter<ModbusSlaveEvents>.constructor`

## Properties

### addListener

> **addListener**: <`K`>(`eventName`, `listener`) => `this`

Defined in: [src/utils/compact-event.ts:82](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/utils/compact-event.ts#L82)

Alias for [on](#on).

Register a listener for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

keyof ModbusSlaveEvents | `K`

Event name to subscribe to.

##### listener

`K` *extends* keyof `ModbusSlaveEvents` ? `ModbusSlaveEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Callback invoked when the event fires.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.addListener`

***

### enableWriteRangeLock

> `readonly` **enableWriteRangeLock**: `boolean`

Defined in: [src/slave/slave.ts:156](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L156)

***

### queueStrategy

> `readonly` **queueStrategy**: [`ModbusQueueStrategy`](TypeAlias.ModbusQueueStrategy)

Defined in: [src/slave/slave.ts:155](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L155)

***

### removeListener

> **removeListener**: <`K`>(`eventName`, `listener`) => `this`

Defined in: [src/utils/compact-event.ts:84](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/utils/compact-event.ts#L84)

Alias for [off](#off).

Remove a previously registered listener for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

keyof ModbusSlaveEvents | `K`

Event name to unsubscribe from.

##### listener

`K` *extends* keyof `ModbusSlaveEvents` ? `ModbusSlaveEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Listener reference to remove.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.removeListener`

## Accessors

### destroyed

#### Get Signature

> **get** **destroyed**(): `boolean`

Defined in: [src/slave/slave.ts:159](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L159)

`true` after [destroy](#destroy) has been called.

##### Returns

`boolean`

## Methods

### addCustomFunctionCode()

> **addCustomFunctionCode**(`cfc`, `response`): `this`

Defined in: [src/slave/slave.ts:2076](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L2076)

Register a custom function code and its handler on this slave.

For RTU transports the descriptor must also include `determineFrameLength` so the
framing layer can determine the total frame length without buffering.

#### Parameters

##### cfc

`P` *extends* `"RTU"` ? [`CustomFunctionCode`](Interface.CustomFunctionCode) & `object` : [`CustomFunctionCode`](Interface.CustomFunctionCode)

Custom function-code descriptor.

##### response

(`unit`, `fc`, `data`, `callback`) => `void`

Handler called to produce the response PDU.

#### Returns

`this`

`this` for chaining.

***

### addUnit()

> **addUnit**(`unit`, `model`): `ModbusSlave`<`P`>

Defined in: [src/slave/slave.ts:2037](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L2037)

Register a unit model that will handle requests for `unit`.

#### Parameters

##### unit

`number`

Unit / slave address (1..247).

##### model

[`ModbusUnitModel`](Interface.ModbusUnitModel)

Handler model implementing the function codes to support.

#### Returns

`ModbusSlave`<`P`>

`this` for chaining.

#### Throws

When `unit` is not an integer in `1..247`.

***

### deleteAccessAuthorizer()

> **deleteAccessAuthorizer**(): `this`

Defined in: [src/slave/slave.ts:2143](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L2143)

Remove the access-control policy installed by [setAccessAuthorizer](#setaccessauthorizer).

After this call all inbound frames flow through the slave without any
access-control gate until a new authorizer is installed.

#### Returns

`this`

`this` for chaining.

***

### destroy()

> **destroy**(): `void`

Defined in: [src/slave/slave.ts:2155](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L2155)

Destroy the slave and release all resources.

After this call the instance is unusable: protocol callbacks are cleaned,
queues are cleared, units and custom function codes are removed, and
listeners are detached.

#### Returns

`void`

***

### emit()

> `protected` **emit**<`K`>(`eventName`, ...`args`): `boolean`

Defined in: [src/utils/compact-event.ts:179](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/utils/compact-event.ts#L179)

Synchronously invoke all listeners for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

keyof ModbusSlaveEvents | `K`

Event name to emit.

##### args

...`K` *extends* keyof `ModbusSlaveEvents` ? `ModbusSlaveEvents`\[`K`] : `never`

Arguments passed to each listener.

#### Returns

`boolean`

`true` if listeners were registered, `false` otherwise.

#### Inherited from

`CompactEventEmitter.emit`

***

### emitLazy()

> `protected` **emitLazy**<`K`>(`eventName`, `payloadFactory`): `boolean`

Defined in: [src/utils/compact-event.ts:265](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/utils/compact-event.ts#L265)

Emit a single-argument event, but only compute the payload if listeners
are registered.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

keyof ModbusSlaveEvents | `K`

Event name to emit.

##### payloadFactory

() => `K` *extends* keyof `ModbusSlaveEvents` ? `ModbusSlaveEvents`\[`K`] : `never`\[`0`]

Factory called once when at least one listener exists.

#### Returns

`boolean`

`true` if listeners were registered, `false` otherwise.

#### Inherited from

`CompactEventEmitter.emitLazy`

***

### off()

> **off**<`K`>(`eventName`, `listener`): `this`

Defined in: [src/utils/compact-event.ts:139](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/utils/compact-event.ts#L139)

Remove a previously registered listener for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

keyof ModbusSlaveEvents | `K`

Event name to unsubscribe from.

##### listener

`K` *extends* keyof `ModbusSlaveEvents` ? `ModbusSlaveEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Listener reference to remove.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.off`

***

### on()

> **on**<`K`>(`eventName`, `listener`): `this`

Defined in: [src/utils/compact-event.ts:101](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/utils/compact-event.ts#L101)

Register a listener for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

keyof ModbusSlaveEvents | `K`

Event name to subscribe to.

##### listener

`K` *extends* keyof `ModbusSlaveEvents` ? `ModbusSlaveEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Callback invoked when the event fires.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.on`

***

### once()

> **once**<`K`>(`eventName`, `listener`): `this`

Defined in: [src/utils/compact-event.ts:121](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/utils/compact-event.ts#L121)

Register a one-time listener for `eventName`.

The listener is removed automatically before it is invoked.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

keyof ModbusSlaveEvents | `K`

Event name to subscribe to.

##### listener

`K` *extends* keyof `ModbusSlaveEvents` ? `ModbusSlaveEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Callback invoked when the event fires.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.once`

***

### removeAllCustomFunctionCodes()

> **removeAllCustomFunctionCodes**(): `this`

Defined in: [src/slave/slave.ts:2104](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L2104)

Remove all custom function codes registered on this slave.

#### Returns

`this`

`this` for chaining.

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: [src/utils/compact-event.ts:162](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/utils/compact-event.ts#L162)

Remove all listeners for a specific event, or for all events.

#### Parameters

##### event?

`unknown`

Optional event name. When omitted, every listener is cleared.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.removeAllListeners`

***

### removeAllUnits()

> **removeAllUnits**(): `this`

Defined in: [src/slave/slave.ts:2061](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L2061)

Unregister every unit model on this slave.

#### Returns

`this`

`this` for chaining.

***

### removeCustomFunctionCode()

> **removeCustomFunctionCode**(`fc`): `this`

Defined in: [src/slave/slave.ts:2093](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L2093)

Unregister a previously added custom function code.

#### Parameters

##### fc

`number`

Function code byte to remove.

#### Returns

`this`

`this` for chaining.

***

### removeUnit()

> **removeUnit**(`unit`): `this`

Defined in: [src/slave/slave.ts:2051](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L2051)

Unregister the model for `unit`.

#### Parameters

##### unit

`number`

Unit / slave address to remove.

#### Returns

`this`

`this` for chaining.

***

### setAccessAuthorizer()

> **setAccessAuthorizer**(`authorizer`): `this`

Defined in: [src/slave/slave.ts:2130](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L2130)

Install an access-control policy on the slave.

The policy is evaluated for every inbound frame:

*   `checkUnit` and `checkAddress` run before dispatch.
*   `checkRuntime` runs after the unit handler produces a successful response
    but before the response is encoded and written.

#### Parameters

##### authorizer

[`AccessAuthorizer`](Interface.AccessAuthorizer)

The policy to enforce. Omit a hook to disable that gate.

#### Returns

`this`

`this` for chaining.

#### Example

```ts
slave.setAccessAuthorizer({
  checkUnit: (unit) => allowedUnits.has(unit),
  checkAddress: (_unit, table, [start, end]) =>
    table === 'holdingRegisters' && start >= 0 && end < 100,
});
```
