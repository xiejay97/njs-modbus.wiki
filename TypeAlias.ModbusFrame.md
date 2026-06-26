# Type Alias: ModbusFrame

> **ModbusFrame** = [`ApplicationDataUnit`](Interface.ApplicationDataUnit) & `object`

Defined in: [src/types.ts:58](https://github.com/xiejay97/njs-modbus/blob/7dff9681f8e407dcc2c5508d6d67f5bce0088b2e/src/types.ts#L58)

A parsed Modbus frame as emitted by the framing layer.

Extends [ApplicationDataUnit](Interface.ApplicationDataUnit) with the raw, on-wire buffer that
produced it. The raw buffer is useful for audit logging, replay, and
diagnostic events.

## Type Declaration

### buffer

> **buffer**: `Buffer`
