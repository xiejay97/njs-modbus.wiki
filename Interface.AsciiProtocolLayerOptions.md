# Interface: AsciiProtocolLayerOptions

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:81](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/ascii-protocol-layer.ts#L81)

User-facing ASCII protocol options.

## Properties

### lenientHex?

> `optional` **lenientHex?**: `boolean`

Defined in: [src/layers/protocol/ascii-protocol-layer.ts:88](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/layers/protocol/ascii-protocol-layer.ts#L88)

Allow lowercase hex digits (`a..f`) in incoming frames.
The Modbus ASCII spec requires uppercase only; enable lenience only when
interoperating with non-compliant peers.

#### Default

```ts
false
```
