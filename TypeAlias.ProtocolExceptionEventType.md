# Type Alias: ProtocolExceptionEventType

> **ProtocolExceptionEventType** = `"function_illegal"` | `"function_not_implemented"` | `"data_value_illegal"` | `"data_address_illegal"` | `"server_device_failure"` | `"gateway_path_unavailable"`

Defined in: [src/slave/types.ts:222](https://github.com/xiejay97/njs-modbus/blob/7dff9681f8e407dcc2c5508d6d67f5bce0088b2e/src/slave/types.ts#L222)

Discriminant for [ProtocolExceptionEvent](Interface.ProtocolExceptionEvent) describing the reason a slave
produced a Modbus exception response.
