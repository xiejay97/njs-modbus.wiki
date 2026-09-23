# Interface: ModbusSlaveOptions\<P>

Defined in: [src/slave/slave.ts:73](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L73)

Construction-time configuration for [ModbusSlave](Class.ModbusSlave).

The `protocol` discriminator selects the application-layer codec (RTU / TCP /
ASCII); `queueStrategy` and `enableWriteRangeLock` tune the frame scheduler.

## Type Parameters

### P

`P` *extends* `"TCP"` | `"RTU"` | `"ASCII"`

Transport protocol literal — `'TCP'`, `'RTU'`, or `'ASCII'`.

## Properties

### enableWriteRangeLock?

> `optional` **enableWriteRangeLock?**: `boolean`

Defined in: [src/slave/slave.ts:96](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L96)

When `queueStrategy` is `'concurrent'`, serialize concurrent write
requests (FC05/06/15/16/22/23) whose address ranges overlap on the same unit.
Set to `false` for purely synchronous in-memory slaves that do not need
the coordination overhead.

#### Default

```ts
true
```

***

### pipelineAdapter

> **pipelineAdapter**: [`AbstractPipelineAdapter`](Interface.AbstractPipelineAdapter)

Defined in: [src/slave/slave.ts:74](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L74)

***

### protocol

> **protocol**: `P` *extends* `"TCP"` ? `object` : `P` *extends* `"RTU"` ? `object` : `object`

Defined in: [src/slave/slave.ts:75](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L75)

***

### queueStrategy?

> `optional` **queueStrategy?**: `P` *extends* `"TCP"` ? [`ModbusQueueStrategy`](TypeAlias.ModbusQueueStrategy) : `"fifo"` | `"drop-stale"` | `"deduplicate"`

Defined in: [src/slave/slave.ts:88](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/slave.ts#L88)

Modbus ADU queue processing strategy.
Controls pruning, deduplication, and scheduling behavior when new frames arrive.

*   'fifo': strict first-in-first-out, execute in queued order.
*   'drop-stale' (default): last-arrived overwrites; new frames clear all stale unexecuted items in the queue.
*   'deduplicate': smart deduplication based on ADU fingerprint.
*   'concurrent': concurrent async dispatch (⚠️ Modbus TCP only, use with caution on RTU bus).
