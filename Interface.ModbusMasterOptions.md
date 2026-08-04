# Interface: ModbusMasterOptions\<P>

Defined in: [src/master/master.ts:57](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L57)

Construction-time configuration for [ModbusMaster](Class.ModbusMaster).

The `protocol` discriminator selects the application-layer codec (RTU / TCP /
ASCII); each protocol accepts an optional `opts` bag (RTU/ASCII framing
options, or `{ transactionId }` for TCP to seed the 16-bit MBAP transaction
counter); `queueStrategy`, `responseTimeout`, and `totalTimeout` tune the
request scheduler; and an optional `customFunctionCodes` array can be seeded at
construction time so the master recognises non-standard function codes
immediately.

## Type Parameters

### P

`P` *extends* `"TCP"` | `"RTU"` | `"ASCII"`

Transport protocol literal — `'TCP'`, `'RTU'`, or `'ASCII'`.

## Properties

### pipelineAdapter

> **pipelineAdapter**: [`AbstractPipelineAdapter`](Interface.AbstractPipelineAdapter)

Defined in: [src/master/master.ts:58](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L58)

***

### protocol

> **protocol**: `P` *extends* `"TCP"` ? `object` : `P` *extends* `"RTU"` ? `object` : `object`

Defined in: [src/master/master.ts:59](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L59)

***

### queueStrategy?

> `optional` **queueStrategy?**: `P` *extends* `"TCP"` ? [`ModbusQueueStrategy`](TypeAlias.ModbusQueueStrategy) : `"fifo"` | `"drop-stale"` | `"deduplicate"`

Defined in: [src/master/master.ts:72](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L72)

Modbus ADU queue processing strategy.
Controls pruning, deduplication, and scheduling behavior when new requests arrive.

*   'fifo': strict first-in-first-out, execute in queued order.
*   'drop-stale' (default): last-arrived overwrites; new requests clear all stale unexecuted items in the queue.
*   'deduplicate': smart deduplication based on ADU fingerprint.
*   'concurrent': concurrent async dispatch (⚠️ Modbus TCP or multi-link Master only, use with caution on RTU bus).

***

### responseTimeout?

> `optional` **responseTimeout?**: `number`

Defined in: [src/master/master.ts:82](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L82)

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

Defined in: [src/master/master.ts:92](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/master/master.ts#L92)

Per-request total timeout in milliseconds - a hard cap on the full
request/response cycle. `Infinity` (default) enforces no cap: a response
that starts arriving but never completes will hang indefinitely. Set a
finite value to guarantee termination; a single request can still opt back
out by passing `Infinity` at the call site. For broadcasts it also caps
the write-completion deadline (falling back to [responseTimeout](#responsetimeout)
when `Infinity`).
