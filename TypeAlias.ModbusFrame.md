# Type Alias: ModbusFrame

> **ModbusFrame** = [`ApplicationDataUnit`](Interface.ApplicationDataUnit) & `object`

Defined in: [src/types.ts:61](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L61)

A parsed Modbus frame as emitted by the framing layer.

Extends [ApplicationDataUnit](Interface.ApplicationDataUnit) with the raw, on-wire buffer that
produced it. The raw buffer is useful for audit logging, replay, and
diagnostic events. For ASCII frames reassembled across multiple transport
chunks, `buffer` instead holds the decoded frame bytes (unit + FC + PDU +
LRC) — the on-wire hex characters are folded into bytes during reception and
are not retained.

## Type Declaration

### buffer

> **buffer**: `Buffer`
