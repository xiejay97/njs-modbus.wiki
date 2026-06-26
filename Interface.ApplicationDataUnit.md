# Interface: ApplicationDataUnit

Defined in: [src/types.ts:27](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/types.ts#L27)

Modbus Application Data Unit (ADU) — the protocol-agnostic, transport-stripped
representation passed between the application layer and the master/slave
orchestrators.

Concretely the framing layers strip away their transport header / trailer
(MBAP for TCP, address + CRC for RTU, `:` / `\r\n` + LRC for ASCII) and
emit a normalized ADU; the inverse path encodes the ADU back onto the wire.

## Properties

### data

> **data**: `Buffer`

Defined in: [src/types.ts:48](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/types.ts#L48)

PDU payload — bytes after the function code and before the transport
checksum (i.e. neither CRC16 nor LRC nor MBAP header is included here).

***

### fc

> **fc**: `number`

Defined in: [src/types.ts:42](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/types.ts#L42)

Modbus function code (1 byte, 0..255; bit 0x80 reserved for exceptions).

***

### transaction?

> `optional` **transaction?**: `number`

Defined in: [src/types.ts:32](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/types.ts#L32)

MBAP transaction identifier (TCP only). Set on TCP, undefined on RTU/ASCII.
16-bit unsigned, big-endian on the wire (per Modbus Messaging on TCP/IP §3.1).

***

### unit

> **unit**: `number`

Defined in: [src/types.ts:37](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/types.ts#L37)

Unit / slave address byte (0..247 per spec; 0 = broadcast, 248..255 reserved).
