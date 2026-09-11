# Variable: NJS\_MODBUS\_VERSION

> `const` **NJS\_MODBUS\_VERSION**: `string` = `localVersion`

Defined in: [src/index.ts:92](https://github.com/xiejay97/njs-modbus/blob/7616af8d00d0a192b89701d38b08d27219c5f742/src/index.ts#L92)

Runtime version string of the installed `njs-modbus` package.

Resolved from the bundler-injected `__VERSION__` define when present;
falls back to `'1.0.0-dev'` for unbundled source consumption (e.g., CI
tests linking the workspace directly). Useful for client-side telemetry,
version-gated diagnostics, and log lines that need to pin protocol
behaviour to a specific release.
