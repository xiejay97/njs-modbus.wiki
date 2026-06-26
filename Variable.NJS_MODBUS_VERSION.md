# Variable: NJS\_MODBUS\_VERSION

> `const` **NJS\_MODBUS\_VERSION**: `string` = `localVersion`

Defined in: [src/index.ts:92](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/index.ts#L92)

Runtime version string of the installed `njs-modbus` package.

Resolved from the bundler-injected `__VERSION__` define when present;
falls back to `'1.0.0-dev'` for unbundled source consumption (e.g., CI
tests linking the workspace directly). Useful for client-side telemetry,
version-gated diagnostics, and log lines that need to pin protocol
behaviour to a specific release.
