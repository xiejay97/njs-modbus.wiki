# Type Alias: AccessAuditEventType

> **AccessAuditEventType** = `"unit_access_denied"` | `"address_access_denied"` | `"runtime_access_denied"`

Defined in: [src/slave/types.ts:279](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/slave/types.ts#L279)

Discriminant for [AccessAuditEvent](Interface.AccessAuditEvent) describing a request that was
rejected by the configured access authorizer.
