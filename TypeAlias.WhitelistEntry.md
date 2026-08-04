# Type Alias: WhitelistEntry

> **WhitelistEntry** = `string` | ((`address`) => `boolean`)

Defined in: [src/utils/ip-whitelist.ts:25](https://github.com/xiejay97/njs-modbus/blob/130ab1bf79c74825e7ec0401d89526ad2cb428bb/src/utils/ip-whitelist.ts#L25)

A single whitelist entry: an exact IP string, an IPv4 CIDR string, or a
custom predicate.

String entries are canonicalized at construction time. Predicate functions
receive the already-canonicalized remote address.
