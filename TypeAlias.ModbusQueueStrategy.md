# Type Alias: ModbusQueueStrategy

> **ModbusQueueStrategy** = `"fifo"` | `"drop-stale"` | `"deduplicate"` | `"concurrent"`

Defined in: [src/types.ts:124](https://github.com/xiejay97/njs-modbus/blob/2d71b71e9af894782e9304983d8eddf4daa9501a/src/types.ts#L124)

Modbus ADU queue processing strategy.

Controls pruning, deduplication, and scheduling behavior when new requests arrive.
