# Interface: ServerId

Defined in: [src/types.ts:69](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L69)

Slave-side configuration block used to answer FC 17 (`REPORT_SERVER_ID`).

Bytes are emitted in the order: `serverId` array → `runIndicatorStatus`
(0x00 OFF / 0xFF ON) → `additionalData`.

## Properties

### additionalData?

> `optional` **additionalData?**: `Buffer`<`ArrayBufferLike`>

Defined in: [src/types.ts:83](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L83)

Additional data bytes. Using Buffer avoids intermediate array conversions.

***

### runIndicatorStatus?

> `optional` **runIndicatorStatus?**: `boolean`

Defined in: [src/types.ts:78](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L78)

Run-indicator status; encoded as 0xFF (ON) or 0x00 (OFF) on the wire.

***

### serverId?

> `optional` **serverId?**: `Uint8Array`<`ArrayBufferLike`>

Defined in: [src/types.ts:73](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/types.ts#L73)

Server ID as a byte array (e.g. single-byte IDs use `[id]`).
