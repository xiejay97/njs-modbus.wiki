# Type Alias: ModbusFrame

> **ModbusFrame** = [`ApplicationDataUnit`](Interface.ApplicationDataUnit) & `object`

Defined in: [src/types.ts:58](https://github.com/xiejay97/njs-modbus/blob/6277040388c5b51bc1b8ef193d60acf51f754e9d/src/types.ts#L58)

A parsed Modbus frame as emitted by the framing layer.

Extends [ApplicationDataUnit](Interface.ApplicationDataUnit) with the raw, on-wire buffer that
produced it. The raw buffer is useful for audit logging, replay, and
diagnostic events.

## Type Declaration

### buffer

> **buffer**: `Buffer`
