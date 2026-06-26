# Function: crc()

> **crc**(`data`, `start`, `end`): `number`

Defined in: [src/utils/crc.ts:62](https://github.com/xiejay97/njs-modbus/blob/e46c321f137c56934b3a29d974338cbd447e5aef/src/utils/crc.ts#L62)

Compute CRC-16 (Modbus) over a single contiguous byte range.

The loop body is deliberately one statement — `crc = TABLE[(crc ^ byte) & 0xff] ^ (crc >>> 8)` —
so V8 keeps `crc` in a register and emits a single 16-bit table load per
byte.

## Parameters

### data

`Uint8Array`

Source bytes (any `Uint8Array`-compatible view, including `Buffer`).

### start

`number`

Inclusive byte offset where the CRC computation starts.

### end

`number`

Exclusive byte offset where the CRC computation stops.

## Returns

`number`

16-bit CRC value in `[0, 0xFFFF]`. Caller is responsible for
little-endian wire encoding (low byte first per Modbus RTU §2.5.1.2).

## Note

Hot Path: Strictly Inline. Do not refactor into sub-routines.
