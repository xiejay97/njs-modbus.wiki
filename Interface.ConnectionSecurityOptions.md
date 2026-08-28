# Interface: ConnectionSecurityOptions

Defined in: [src/plugins/connection-security-options.ts:26](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/plugins/connection-security-options.ts#L26)

Shared security and resource-limit options for TCP and UDP server physical
layers.

The same field names are used for both transports. For UDP, `maxConnections`
and `maxConnectionsPerIp` limit concurrent peers rather than OS-level
connections.

## Properties

### idleTimeout?

> `optional` **idleTimeout?**: `number`

Defined in: [src/plugins/connection-security-options.ts:57](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/plugins/connection-security-options.ts#L57)

Inactivity timeout before a connection or peer pipeline is automatically
destroyed (unit: ms).

If omitted, no idle timeout is enforced for either TCP or UDP. `0`
disables the timer.

***

### maxConnections?

> `optional` **maxConnections?**: `number`

Defined in: [src/plugins/connection-security-options.ts:40](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/plugins/connection-security-options.ts#L40)

Maximum number of concurrent connections (TCP) or peers (UDP).

If omitted, no limit is enforced. `0` is treated as "no limit".

***

### maxConnectionsPerIp?

> `optional` **maxConnectionsPerIp?**: `number`

Defined in: [src/plugins/connection-security-options.ts:48](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/plugins/connection-security-options.ts#L48)

Maximum number of concurrent connections (TCP) or peers (UDP) allowed from
a single remote IP address.

If omitted, no limit is enforced. `0` is treated as "no limit".

***

### whitelist?

> `optional` **whitelist?**: [`WhitelistEntry`](TypeAlias.WhitelistEntry)\[]

Defined in: [src/plugins/connection-security-options.ts:33](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/plugins/connection-security-options.ts#L33)

Allowed remote addresses. Each entry is either an exact IP string, an IPv4
CIDR string, or a predicate that receives the canonicalized address.

If omitted or empty, all addresses are allowed.
