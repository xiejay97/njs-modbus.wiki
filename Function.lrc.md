# Function: lrc()

> **lrc**(`data`, `start`, `end`): `number`

Defined in: [src/utils/lrc.ts:33](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/utils/lrc.ts#L33)

Compute Modbus ASCII LRC (Longitudinal Redundancy Check, V1.1b3 §2.5.2.2).

Algorithm — sum all bytes in the range, take the two's complement of the
low 8 bits, return as a single byte. Equivalent to the spec's
`((-sum) & 0xff)` formulation.

On the wire ASCII frames carry the LRC as two hex characters
before the `\r\n` terminator — caller is responsible for hex encoding.

## Parameters

### data

`Uint8Array`

Source bytes (the binary-decoded PDU including unit + FC + payload).

### start

`number`

Inclusive byte offset where the LRC computation starts.

### end

`number`

Exclusive byte offset where the LRC computation stops.

## Returns

`number`

8-bit LRC value in `[0, 0xFF]`.

## Note

Hot Path: Strictly Inline. Do not refactor into sub-routines.
