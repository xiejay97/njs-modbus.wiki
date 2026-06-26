# Type Alias: ModbusQueueStrategy

> **ModbusQueueStrategy** = `"fifo"` | `"drop-stale"` | `"deduplicate"` | `"concurrent"`

Defined in: [src/types.ts:124](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/types.ts#L124)

Modbus ADU queue processing strategy.

Controls pruning, deduplication, and scheduling behavior when new requests arrive.
