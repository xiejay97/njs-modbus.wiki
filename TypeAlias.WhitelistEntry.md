# Type Alias: WhitelistEntry

> **WhitelistEntry** = `string` | ((`address`) => `boolean`)

Defined in: [src/utils/ip-whitelist.ts:25](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/utils/ip-whitelist.ts#L25)

A single whitelist entry: an exact IP string, an IPv4 CIDR string, or a
custom predicate.

String entries are canonicalized at construction time. Predicate functions
receive the already-canonicalized remote address.
