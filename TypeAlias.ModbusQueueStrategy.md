# Type Alias: ModbusQueueStrategy

> **ModbusQueueStrategy** = `"fifo"` | `"drop-stale"` | `"deduplicate"` | `"concurrent"`

Defined in: [src/types.ts:124](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/types.ts#L124)

Modbus ADU queue processing strategy.

Controls pruning, deduplication, and scheduling behavior when new requests arrive.
