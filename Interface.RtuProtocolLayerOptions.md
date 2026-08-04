# Interface: RtuProtocolLayerOptions

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:84](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/layers/protocol/rtu-protocol-layer.ts#L84)

User-facing RTU protocol options (supports both bit and ms units).

## Properties

### baudRate?

> `optional` **baudRate?**: `number`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:89](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/layers/protocol/rtu-protocol-layer.ts#L89)

Serial baud rate, in bits per second.
Required when using `{ unit: 'bit', value: N }` timing values; ignored otherwise.

***

### interCharTimeout?

> `optional` **interCharTimeout?**: `RtuTimingValue`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:113](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/layers/protocol/rtu-protocol-layer.ts#L113)

Inter-character timeout (Modbus RTU t1.5). Opt-in; **disabled** by default.

*   `1` or `{ unit: 'ms', value: 1 }` — 1 ms
*   `{ unit: 'bit', value: 21 }` — bit-time approximation (~1.5 char times)
*   `0` — disable explicitly

Per Modbus V1.02 §2.5.1.1, at baud rates > 19200 a fixed 0.75 ms is used
regardless of the bit value.

***

### intervalBetweenFrames?

> `optional` **intervalBetweenFrames?**: `RtuTimingValue`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:102](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/layers/protocol/rtu-protocol-layer.ts#L102)

Inter-frame silence (Modbus RTU t3.5).

*   `20` or `{ unit: 'ms', value: 20 }` — 20 ms
*   `{ unit: 'bit', value: 38.5 }` — spec bit-time approximation (default when `baudRate` is provided)
*   `0` — disable t3.5 timing (immediate parse on every chunk; useful for
    lossless transports such as RTU-over-TCP or PTY-based tests where the
    wire's silence semantics do not apply)

Per Modbus V1.02 §2.5.1.1, at baud rates > 19200 a fixed 1.75 ms is used
regardless of the bit value.

***

### strictTiming?

> `optional` **strictTiming?**: `boolean`

Defined in: [src/layers/protocol/rtu-protocol-layer.ts:120](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/layers/protocol/rtu-protocol-layer.ts#L120)

Enforces strict Modbus RTU timing. When true, any frame containing a t1.5
inter-character timeout event will be discarded immediately, even if the
CRC16 is valid.

#### Default

```ts
false
```
