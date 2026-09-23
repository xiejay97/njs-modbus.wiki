# Type Alias: ProtocolExceptionEventType

> **ProtocolExceptionEventType** = `"function_illegal"` | `"function_not_implemented"` | `"data_value_illegal"` | `"data_address_illegal"` | `"server_device_failure"` | `"gateway_path_unavailable"`

Defined in: [src/slave/types.ts:222](https://github.com/xiejay97/njs-modbus/blob/6d729a38ee5a9d9f795cdb1601b47a956bb69473/src/slave/types.ts#L222)

Discriminant for [ProtocolExceptionEvent](Interface.ProtocolExceptionEvent) describing the reason a slave
produced a Modbus exception response.
