# Type Alias: AccessAuditEventType

> **AccessAuditEventType** = `"unit_access_denied"` | `"address_access_denied"` | `"runtime_access_denied"`

Defined in: [src/slave/types.ts:279](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/slave/types.ts#L279)

Discriminant for [AccessAuditEvent](Interface.AccessAuditEvent) describing a request that was
rejected by the configured access authorizer.
