# Interface: ModbusMasterOptions\<P>

Defined in: [src/master/master.ts:56](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/master/master.ts#L56)

Construction-time configuration for [ModbusMaster](Class.ModbusMaster).

The `protocol` discriminator selects the application-layer codec (RTU / TCP /
ASCII); each protocol accepts an optional `opts` bag (RTU/ASCII framing
options, or `{ transactionId }` for TCP to seed the 16-bit MBAP transaction
counter); `queueStrategy` and `timeout` tune the request scheduler; and an
optional `customFunctionCodes` array can be seeded at construction time so the
master recognises non-standard function codes immediately.

## Type Parameters

### P

`P` *extends* `"TCP"` | `"RTU"` | `"ASCII"`

Transport protocol literal — `'TCP'`, `'RTU'`, or `'ASCII'`.

## Properties

### pipelineAdapter

> **pipelineAdapter**: [`AbstractPipelineAdapter`](Interface.AbstractPipelineAdapter)

Defined in: [src/master/master.ts:57](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/master/master.ts#L57)

***

### protocol

> **protocol**: `P` *extends* `"TCP"` ? `object` : `P` *extends* `"RTU"` ? `object` : `object`

Defined in: [src/master/master.ts:58](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/master/master.ts#L58)

***

### queueStrategy?

> `optional` **queueStrategy?**: `P` *extends* `"TCP"` ? [`ModbusQueueStrategy`](TypeAlias.ModbusQueueStrategy) : `"fifo"` | `"drop-stale"` | `"deduplicate"`

Defined in: [src/master/master.ts:71](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/master/master.ts#L71)

Modbus ADU queue processing strategy.
Controls pruning, deduplication, and scheduling behavior when new requests arrive.

*   'fifo': strict first-in-first-out, execute in queued order.
*   'drop-stale' (default): last-arrived overwrites; new requests clear all stale unexecuted items in the queue.
*   'deduplicate': smart deduplication based on ADU fingerprint.
*   'concurrent': concurrent async dispatch (⚠️ Modbus TCP or multi-link Master only, use with caution on RTU bus).

***

### timeout?

> `optional` **timeout?**: `number`

Defined in: [src/master/master.ts:73](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/master/master.ts#L73)

Per-request timeout in ms. Default 1000.
