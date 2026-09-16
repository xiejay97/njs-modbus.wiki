# Type Alias: WhitelistEntry

> **WhitelistEntry** = `string` | ((`address`) => `boolean`)

Defined in: [src/utils/ip-whitelist.ts:25](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/utils/ip-whitelist.ts#L25)

A single whitelist entry: an exact IP string, an IPv4 CIDR string, or a
custom predicate.

String entries are canonicalized at construction time. Predicate functions
receive the already-canonicalized remote address.
