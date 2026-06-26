# Interface: AccessAuditEvent

Defined in: [src/slave/types.ts:300](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L300)

Payload emitted with the `accessAudit` event when a request is rejected by
the configured access authorizer.

## Example

```ts
slave.on('accessAudit', (event) => {
  logger.warn({ audit: event }, 'modbus access denied');
});
```

## See

[AccessAuditEventType](TypeAlias.AccessAuditEventType) [AccessAuthorizer](Interface.AccessAuthorizer)

## Properties

### data

> **data**: `Buffer`

Defined in: [src/slave/types.ts:323](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L323)

Snapshot of the PDU payload that triggered the audit event.
This is a copy of the original bytes and is safe to inspect or log.

***

### fc

> **fc**: `number`

Defined in: [src/slave/types.ts:317](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L317)

Modbus function code byte (0..255).

***

### message

> **message**: `string`

Defined in: [src/slave/types.ts:308](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L308)

Human-readable description of the audit event; sufficient to diagnose the
problem without inspecting [data](#data).

***

### transaction?

> `optional` **transaction?**: `number`

Defined in: [src/slave/types.ts:311](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L311)

TCP MBAP transaction identifier (big-endian, 16-bit), when available.

***

### type

> **type**: [`AccessAuditEventType`](TypeAlias.AccessAuditEventType)

Defined in: [src/slave/types.ts:302](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L302)

Audit classification; see [AccessAuditEventType](TypeAlias.AccessAuditEventType).

***

### unit

> **unit**: `number`

Defined in: [src/slave/types.ts:314](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L314)

Modbus unit/slave address byte (0..247).
