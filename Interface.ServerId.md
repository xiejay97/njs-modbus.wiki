# Interface: ServerId

Defined in: [src/types.ts:66](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/types.ts#L66)

Slave-side configuration block used to answer FC 17 (`REPORT_SERVER_ID`).

Bytes are emitted in the order: `serverId` array → `runIndicatorStatus`
(0x00 OFF / 0xFF ON) → `additionalData`.

## Properties

### additionalData?

> `optional` **additionalData?**: `Buffer`<`ArrayBufferLike`>

Defined in: [src/types.ts:80](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/types.ts#L80)

Additional data bytes. Using Buffer avoids intermediate array conversions.

***

### runIndicatorStatus?

> `optional` **runIndicatorStatus?**: `boolean`

Defined in: [src/types.ts:75](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/types.ts#L75)

Run-indicator status; encoded as 0xFF (ON) or 0x00 (OFF) on the wire.

***

### serverId?

> `optional` **serverId?**: `Uint8Array`<`ArrayBufferLike`>

Defined in: [src/types.ts:70](https://github.com/xiejay97/njs-modbus/blob/94934af5319b7b0abe61b011b1042da42b268289/src/types.ts#L70)

Server ID as a byte array (e.g. single-byte IDs use `[id]`).
