# Interface: AsciiProtocolLayerOptions

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:73](https://github.com/xiejay97/njs-modbus/blob/e46c321f137c56934b3a29d974338cbd447e5aef/src/layers/protocol/ascii-protocol-layer.ts#L73)

User-facing ASCII protocol options.

## Properties

### lenientHex?

> `optional` **lenientHex?**: `boolean`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:80](https://github.com/xiejay97/njs-modbus/blob/e46c321f137c56934b3a29d974338cbd447e5aef/src/layers/protocol/ascii-protocol-layer.ts#L80)

Allow lowercase hex digits (`a..f`) in incoming frames.
The Modbus ASCII spec requires uppercase only; enable lenience only when
interoperating with non-compliant peers.

#### Default

```ts
false
```
