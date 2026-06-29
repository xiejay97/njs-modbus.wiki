# Type Alias: ProtocolExceptionEventType

> **ProtocolExceptionEventType** = `"function_illegal"` | `"function_not_implemented"` | `"data_value_illegal"` | `"data_address_illegal"` | `"server_device_failure"` | `"gateway_path_unavailable"`

Defined in: [src/slave/types.ts:222](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/slave/types.ts#L222)

Discriminant for [ProtocolExceptionEvent](Interface.ProtocolExceptionEvent) describing the reason a slave
produced a Modbus exception response.
