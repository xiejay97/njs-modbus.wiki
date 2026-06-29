# Interface: ProtocolExceptionEvent

Defined in: [src/slave/types.ts:249](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/slave/types.ts#L249)

Payload emitted with the `protocolException` event when the slave responds
with a Modbus exception function code.

## Example

```ts
slave.on('protocolException', (event) => {
  logger.info({ exception: event }, 'modbus exception');
});
```

## See

[ProtocolExceptionEventType](TypeAlias.ProtocolExceptionEventType)

## Properties

### data

> **data**: `Buffer`

Defined in: [src/slave/types.ts:272](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/slave/types.ts#L272)

Snapshot of the PDU payload that triggered the exception.
This is a copy of the original bytes and is safe to inspect or log.

***

### fc

> **fc**: `number`

Defined in: [src/slave/types.ts:266](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/slave/types.ts#L266)

Modbus function code byte (0..255).

***

### message

> **message**: `string`

Defined in: [src/slave/types.ts:257](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/slave/types.ts#L257)

Human-readable description of the failure; sufficient to diagnose the
problem without inspecting [data](#data).

***

### transaction?

> `optional` **transaction?**: `number`

Defined in: [src/slave/types.ts:260](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/slave/types.ts#L260)

TCP MBAP transaction identifier (big-endian, 16-bit), when available.

***

### type

> **type**: [`ProtocolExceptionEventType`](TypeAlias.ProtocolExceptionEventType)

Defined in: [src/slave/types.ts:251](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/slave/types.ts#L251)

Error classification; see [ProtocolExceptionEventType](TypeAlias.ProtocolExceptionEventType).

***

### unit

> **unit**: `number`

Defined in: [src/slave/types.ts:263](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/slave/types.ts#L263)

Modbus unit/slave address byte (0..247).
