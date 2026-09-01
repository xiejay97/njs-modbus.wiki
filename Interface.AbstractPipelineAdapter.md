# Interface: AbstractPipelineAdapter

Defined in: [src/layers/abstract-pipeline-adapter.ts:31](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/layers/abstract-pipeline-adapter.ts#L31)

Structural contract for a write-only adapter that sits between a protocol
layer and the underlying transport.

Implementations are provided by the plugin layer (serial / TCP / UDP); the
protocol layer only needs the [write](#write) contract and the `data` event.

## Properties

### emit

> **emit**: (`event`, `data`) => `boolean`

Defined in: [src/layers/abstract-pipeline-adapter.ts:47](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/layers/abstract-pipeline-adapter.ts#L47)

Emit a `data` event.

#### Parameters

##### event

`"data"`

##### data

`Buffer`

#### Returns

`boolean`

***

### off

> **off**: (`event`, `listener`) => `this`

Defined in: [src/layers/abstract-pipeline-adapter.ts:45](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/layers/abstract-pipeline-adapter.ts#L45)

Unsubscribe from the `data` event.

#### Parameters

##### event

`"data"`

##### listener

(`data`) => `void`

#### Returns

`this`

***

### on

> **on**: (`event`, `listener`) => `this`

Defined in: [src/layers/abstract-pipeline-adapter.ts:41](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/layers/abstract-pipeline-adapter.ts#L41)

Subscribe to the `data` event.

#### Parameters

##### event

`"data"`

##### listener

(`data`) => `void`

#### Returns

`this`

***

### once

> **once**: (`event`, `listener`) => `this`

Defined in: [src/layers/abstract-pipeline-adapter.ts:43](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/layers/abstract-pipeline-adapter.ts#L43)

Subscribe once to the `data` event.

#### Parameters

##### event

`"data"`

##### listener

(`data`) => `void`

#### Returns

`this`

***

### write

> **write**: (`data`, `cb?`) => `void`

Defined in: [src/layers/abstract-pipeline-adapter.ts:38](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/layers/abstract-pipeline-adapter.ts#L38)

Write a raw frame to the transport.

#### Parameters

##### data

`Buffer`

Encoded frame bytes to transmit; must not be modified.

##### cb?

(`err`) => `void`

Optional callback invoked once the write completes or fails.

#### Returns

`void`
