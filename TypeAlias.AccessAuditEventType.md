# Type Alias: AccessAuditEventType

> **AccessAuditEventType** = `"unit_access_denied"` | `"address_access_denied"` | `"runtime_access_denied"`

Defined in: [src/slave/types.ts:279](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/slave/types.ts#L279)

Discriminant for [AccessAuditEvent](Interface.AccessAuditEvent) describing a request that was
rejected by the configured access authorizer.
