# Type Alias: AccessAuditEventType

> **AccessAuditEventType** = `"unit_access_denied"` | `"address_access_denied"` | `"runtime_access_denied"`

Defined in: [src/slave/types.ts:279](https://github.com/xiejay97/njs-modbus/blob/5e1569bfc4c73e27890fa18a7b848a35c1ae7bde/src/slave/types.ts#L279)

Discriminant for [AccessAuditEvent](Interface.AccessAuditEvent) describing a request that was
rejected by the configured access authorizer.
