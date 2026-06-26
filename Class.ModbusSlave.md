# Class: ModbusSlave\<P>

Defined in: [src/slave/slave.ts:154](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L154)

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

Defined in: [src/slave/slave.ts:185](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L185)

#### Parameters

##### options

[`ModbusSlaveOptions`](Interface.ModbusSlaveOptions)<`P`>

Construction options; `protocol` is mandatory,
`queueStrategy` defaults to `'drop-stale'`, and `enableWriteRangeLock`
defaults to `true`.

#### Returns

`ModbusSlave`<`P`>

#### Throws

`Error('Concurrent mode requires a Modbus TCP protocol layer')`
when `queueStrategy: 'concurrent'` is paired with a non-TCP protocol.

#### Overrides

`CompactEventEmitter<ModbusSlaveEvents>.constructor`

## Properties

### addListener

> **addListener**: <`K`>(`eventName`, `listener`) => `this`

Defined in: [src/utils/compact-event.ts:82](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/utils/compact-event.ts#L82)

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

Defined in: [src/slave/slave.ts:156](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L156)

***

### queueStrategy

> `readonly` **queueStrategy**: [`ModbusQueueStrategy`](TypeAlias.ModbusQueueStrategy)

Defined in: [src/slave/slave.ts:155](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L155)

***

### removeListener

> **removeListener**: <`K`>(`eventName`, `listener`) => `this`

Defined in: [src/utils/compact-event.ts:84](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/utils/compact-event.ts#L84)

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

Defined in: [src/slave/slave.ts:159](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L159)

`true` after [destroy](#destroy) has been called.

##### Returns

`boolean`

## Methods

### addCustomFunctionCode()

> **addCustomFunctionCode**(`cfc`, `response`): `void`

Defined in: [src/slave/slave.ts:2070](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L2070)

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

`void`

`this` for chaining.

***

### addUnit()

> **addUnit**(`unit`, `model`): `ModbusSlave`<`P`>

Defined in: [src/slave/slave.ts:2033](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L2033)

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

> **deleteAccessAuthorizer**(): `void`

Defined in: [src/slave/slave.ts:2133](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L2133)

Remove the access-control policy installed by [setAccessAuthorizer](#setaccessauthorizer).

After this call all inbound frames flow through the slave without any
access-control gate until a new authorizer is installed.

#### Returns

`void`

`this` for chaining.

***

### destroy()

> **destroy**(): `void`

Defined in: [src/slave/slave.ts:2146](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L2146)

Destroy the slave and release all resources.

After this call the instance is unusable: protocol callbacks are cleaned,
queues are cleared, units and custom function codes are removed, and
listeners are detached.

#### Returns

`void`

`this` for chaining.

***

### emit()

> `protected` **emit**<`K`>(`eventName`, ...`args`): `boolean`

Defined in: [src/utils/compact-event.ts:179](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/utils/compact-event.ts#L179)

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

Defined in: [src/utils/compact-event.ts:265](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/utils/compact-event.ts#L265)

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

Defined in: [src/utils/compact-event.ts:139](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/utils/compact-event.ts#L139)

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

Defined in: [src/utils/compact-event.ts:101](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/utils/compact-event.ts#L101)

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

Defined in: [src/utils/compact-event.ts:121](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/utils/compact-event.ts#L121)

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

> **removeAllCustomFunctionCodes**(): `void`

Defined in: [src/slave/slave.ts:2096](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L2096)

Remove all custom function codes registered on this slave.

#### Returns

`void`

`this` for chaining.

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: [src/utils/compact-event.ts:162](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/utils/compact-event.ts#L162)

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

> **removeAllUnits**(): `void`

Defined in: [src/slave/slave.ts:2056](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L2056)

Unregister every unit model on this slave.

#### Returns

`void`

`this` for chaining.

***

### removeCustomFunctionCode()

> **removeCustomFunctionCode**(`fc`): `void`

Defined in: [src/slave/slave.ts:2086](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L2086)

Unregister a previously added custom function code.

#### Parameters

##### fc

`number`

Function code byte to remove.

#### Returns

`void`

`this` for chaining.

***

### removeUnit()

> **removeUnit**(`unit`): `void`

Defined in: [src/slave/slave.ts:2047](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L2047)

Unregister the model for `unit`.

#### Parameters

##### unit

`number`

Unit / slave address to remove.

#### Returns

`void`

`this` for chaining.

***

### setAccessAuthorizer()

> **setAccessAuthorizer**(`authorizer`): `void`

Defined in: [src/slave/slave.ts:2121](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/slave/slave.ts#L2121)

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

`void`

`this` for chaining.

#### Example

```ts
slave.setAccessAuthorizer({
  checkUnit: (unit) => allowedUnits.has(unit),
  checkAddress: (_unit, table, [start, end]) =>
    table === 'holdingRegisters' && start >= 0 && end < 100,
});
```
