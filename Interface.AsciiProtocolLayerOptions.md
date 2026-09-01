# Interface: AsciiProtocolLayerOptions

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:73](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/layers/protocol/ascii-protocol-layer.ts#L73)

User-facing ASCII protocol options.

## Properties

### lenientHex?

> `optional` **lenientHex?**: `boolean`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:80](https://github.com/xiejay97/njs-modbus/blob/e52523a60728444600c802b3fedde6be449e1c9c/src/layers/protocol/ascii-protocol-layer.ts#L80)

Allow lowercase hex digits (`a..f`) in incoming frames.
The Modbus ASCII spec requires uppercase only; enable lenience only when
interoperating with non-compliant peers.

#### Default

```ts
false
```
