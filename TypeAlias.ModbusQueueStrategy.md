# Type Alias: ModbusQueueStrategy

> **ModbusQueueStrategy** = `"fifo"` | `"drop-stale"` | `"deduplicate"` | `"concurrent"`

Defined in: [src/types.ts:124](https://github.com/xiejay97/njs-modbus/blob/e46c321f137c56934b3a29d974338cbd447e5aef/src/types.ts#L124)

Modbus ADU queue processing strategy.

Controls pruning, deduplication, and scheduling behavior when new requests arrive.
