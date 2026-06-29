# Function: generateAduHashFingerprint()

> **generateAduHashFingerprint**(`buffer`, `n1?`, `n2?`, `n3?`, `n4?`): `number`

Defined in: [src/utils/adu-fingerprint.ts:42](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/utils/adu-fingerprint.ts#L42)

Compute a 32-bit MurmurHash3-x86 fingerprint over up to four single-byte
header arguments concatenated with an optional binary buffer.

Used as the canonical hashing primitive for `aduFingerprint` — the
deduplication queue strategy keys on this value, so the algorithm must be
stable across releases (any change here invalidates in-flight queue state
for callers running a mixed-version cluster).

The four header bytes are packed little-endian into the same 32-bit word
as the buffer payload, so e.g. `(unit, fc, length-byte)` with no buffer
produces the exact same hash as a 3-byte buffer with no header.

## Parameters

### buffer

`Buffer`<`ArrayBufferLike`> | `null`

Trailing binary payload, or `null` for header-only hashing.

### n1?

`number`

Optional 1st header byte (low 8 bits used; rest discarded).

### n2?

`number`

Optional 2nd header byte.

### n3?

`number`

Optional 3rd header byte.

### n4?

`number`

Optional 4th header byte.

## Returns

`number`

32-bit unsigned hash in `[0, 0xFFFFFFFF]`.

## Note

Hot Path: Strictly Inline. Do not refactor into sub-routines.
