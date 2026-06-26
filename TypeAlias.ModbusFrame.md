# Type Alias: ModbusFrame

> **ModbusFrame** = [`ApplicationDataUnit`](Interface.ApplicationDataUnit) & `object`

Defined in: [src/types.ts:58](https://github.com/xiejay97/njs-modbus/blob/e46c321f137c56934b3a29d974338cbd447e5aef/src/types.ts#L58)

A parsed Modbus frame as emitted by the framing layer.

Extends [ApplicationDataUnit](Interface.ApplicationDataUnit) with the raw, on-wire buffer that
produced it. The raw buffer is useful for audit logging, replay, and
diagnostic events.

## Type Declaration

### buffer

> **buffer**: `Buffer`
