# Type Alias: ModbusQueueStrategy

> **ModbusQueueStrategy** = `"fifo"` | `"drop-stale"` | `"deduplicate"` | `"concurrent"`

Defined in: [src/types.ts:124](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/types.ts#L124)

Modbus ADU queue processing strategy.

Controls pruning, deduplication, and scheduling behavior when new requests arrive.
