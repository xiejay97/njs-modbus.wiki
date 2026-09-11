# Interface: ModbusMasterOptions\<P>

Defined in: [src/master/master.ts:56](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/master/master.ts#L56)

Construction-time configuration for [ModbusMaster](Class.ModbusMaster).

The `protocol` discriminator selects the application-layer codec (RTU / TCP /
ASCII); each protocol accepts an optional `opts` bag (RTU/ASCII framing
options, or `{ transactionId }` for TCP to seed the 16-bit MBAP transaction
counter); `queueStrategy`, `responseTimeout`, and `totalTimeout` tune the
request scheduler. Non-standard function codes are registered after
construction via [ModbusMaster#addCustomFunctionCode](Class.ModbusMaster#addcustomfunctioncode).

## Type Parameters

### P

`P` *extends* `"TCP"` | `"RTU"` | `"ASCII"`

Transport protocol literal — `'TCP'`, `'RTU'`, or `'ASCII'`.

## Properties

### pipelineAdapter

> **pipelineAdapter**: [`AbstractPipelineAdapter`](Interface.AbstractPipelineAdapter)

Defined in: [src/master/master.ts:57](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/master/master.ts#L57)

***

### protocol

> **protocol**: `P` *extends* `"TCP"` ? `object` : `P` *extends* `"RTU"` ? `object` : `object`

Defined in: [src/master/master.ts:58](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/master/master.ts#L58)

***

### queueStrategy?

> `optional` **queueStrategy?**: `P` *extends* `"TCP"` ? [`ModbusQueueStrategy`](TypeAlias.ModbusQueueStrategy) : `"fifo"` | `"drop-stale"` | `"deduplicate"`

Defined in: [src/master/master.ts:71](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/master/master.ts#L71)

Modbus ADU queue processing strategy.
Controls pruning, deduplication, and scheduling behavior when new requests arrive.

*   'fifo': strict first-in-first-out, execute in queued order.
*   'drop-stale' (default): last-arrived overwrites; new requests clear all stale unexecuted items in the queue.
*   'deduplicate': smart deduplication based on ADU fingerprint.
*   'concurrent': concurrent async dispatch (⚠️ Modbus TCP or multi-link Master only, use with caution on RTU bus).

***

### responseTimeout?

> `optional` **responseTimeout?**: `number`

Defined in: [src/master/master.ts:81](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/master/master.ts#L81)

Per-request response timeout in milliseconds - the deadline for the first
response byte ("data started returning"). When the deadline elapses with no
inbound bytes the request is rejected with `Error('Request timed out')`.
The deadline is disarmed as soon as the protocol layer signals that the
response has started arriving (per-transaction for TCP, single in-flight for
RTU/ASCII). `Infinity` disables the first-byte deadline entirely (the
[totalTimeout](#totaltimeout) then guards the cycle, when finite). Default `1000`.

***

### totalTimeout?

> `optional` **totalTimeout?**: `number`

Defined in: [src/master/master.ts:91](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/master/master.ts#L91)

Per-request total timeout in milliseconds - a hard cap on the full
request/response cycle. `Infinity` (default) enforces no cap: a response
that starts arriving but never completes will hang indefinitely. Set a
finite value to guarantee termination; a single request can still opt back
out by passing `Infinity` at the call site. Timeouts are response
deadlines: they never apply to broadcasts (no response is awaited —
a broadcast settles at write completion).
