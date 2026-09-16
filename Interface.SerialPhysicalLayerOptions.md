# Interface: SerialPhysicalLayerOptions

Defined in: [src/plugins/serial/serial-physical-layer.ts:30](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L30)

Construction-time configuration for [SerialPhysicalLayer](Class.SerialPhysicalLayer).

Forwarded almost verbatim to `node-serialport`; the per-field doc strings
mirror the upstream `OpenOptions` semantics so users do not have to cross-
reference two manuals. The path / baudRate pair is the only required
tuple — every other field has a hardware-safe default.

## Properties

### baudRate

> **baudRate**: `number`

Defined in: [src/plugins/serial/serial-physical-layer.ts:36](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L36)

The baud rate of the port to be opened. This should match one of the commonly available baud rates, such as 110, 300, 1200, 2400, 4800, 9600, 14400, 19200, 38400, 57600, or 115200. Custom rates are supported best effort per platform. The device connected to the serial port is not guaranteed to support the requested baud rate, even if the port itself supports that baud rate.

***

### dataBits?

> `optional` **dataBits?**: `5` | `6` | `8` | `7`

Defined in: [src/plugins/serial/serial-physical-layer.ts:38](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L38)

Must be one of these: 5, 6, 7, or 8. Defaults to 8

***

### endOnClose?

> `optional` **endOnClose?**: `boolean`

Defined in: [src/plugins/serial/serial-physical-layer.ts:58](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L58)

Emit 'end' on port close. Defaults to false

***

### highWaterMark?

> `optional` **highWaterMark?**: `number`

Defined in: [src/plugins/serial/serial-physical-layer.ts:56](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L56)

The size of the read and write buffers. Defaults to 64k

***

### hupcl?

> `optional` **hupcl?**: `boolean`

Defined in: [src/plugins/serial/serial-physical-layer.ts:54](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L54)

drop DTR on close. Defaults to true

***

### lock?

> `optional` **lock?**: `boolean`

Defined in: [src/plugins/serial/serial-physical-layer.ts:40](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L40)

Prevent other processes from opening the port. Windows does not currently support `false`. Defaults to true

***

### parity?

> `optional` **parity?**: `"none"` | `"even"` | `"odd"` | `"mark"` | `"space"`

Defined in: [src/plugins/serial/serial-physical-layer.ts:44](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L44)

Device parity. Defaults to none

***

### path

> **path**: `string`

Defined in: [src/plugins/serial/serial-physical-layer.ts:32](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L32)

The system path of the serial port you want to open. For example, `/dev/tty.XXX` on Mac/Linux, or `COM1` on Windows

***

### rtscts?

> `optional` **rtscts?**: `boolean`

Defined in: [src/plugins/serial/serial-physical-layer.ts:46](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L46)

Flow control Setting. Defaults to false

***

### rtsMode?

> `optional` **rtsMode?**: `"handshake"` | `"enable"` | `"toggle"`

Defined in: [src/plugins/serial/serial-physical-layer.ts:64](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L64)

RTS mode. Defaults to handshake (Windows only)

***

### stopBits?

> `optional` **stopBits?**: `1` | `2` | `1.5`

Defined in: [src/plugins/serial/serial-physical-layer.ts:42](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L42)

Must be 1, 1.5 or 2. Defaults to 1

***

### vmin?

> `optional` **vmin?**: `number`

Defined in: [src/plugins/serial/serial-physical-layer.ts:60](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L60)

see `man termios`. Defaults to 1 (Darwin/Linux only)

***

### vtime?

> `optional` **vtime?**: `number`

Defined in: [src/plugins/serial/serial-physical-layer.ts:62](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L62)

see `man termios`. Defaults to 0 (Darwin/Linux only)

***

### xany?

> `optional` **xany?**: `boolean`

Defined in: [src/plugins/serial/serial-physical-layer.ts:52](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L52)

Flow control Setting. Defaults to false

***

### xoff?

> `optional` **xoff?**: `boolean`

Defined in: [src/plugins/serial/serial-physical-layer.ts:50](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L50)

Flow control Setting. Defaults to false

***

### xon?

> `optional` **xon?**: `boolean`

Defined in: [src/plugins/serial/serial-physical-layer.ts:48](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/plugins/serial/serial-physical-layer.ts#L48)

Flow control Setting. Defaults to false
