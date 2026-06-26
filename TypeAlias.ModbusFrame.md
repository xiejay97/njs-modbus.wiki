# Type Alias: ModbusFrame

> **ModbusFrame** = [`ApplicationDataUnit`](Interface.ApplicationDataUnit) & `object`

Defined in: [src/types.ts:58](https://github.com/xiejay97/njs-modbus/blob/d05868417255f51043147cf7540910782699c6c9/src/types.ts#L58)

A parsed Modbus frame as emitted by the framing layer.

Extends [ApplicationDataUnit](Interface.ApplicationDataUnit) with the raw, on-wire buffer that
produced it. The raw buffer is useful for audit logging, replay, and
diagnostic events.

## Type Declaration

### buffer

> **buffer**: `Buffer`
