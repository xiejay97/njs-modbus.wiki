# Class: ModbusMaster\<P>

Defined in: [src/master/master.ts:233](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L233)

Modbus master / client orchestrator.

One instance owns:

1.  A single [AbstractProtocolLayer](Class.AbstractProtocolLayer) (RTU / TCP / ASCII codec) created
    at construction time.
2.  A single [AbstractPipelineAdapter](Interface.AbstractPipelineAdapter) supplied at construction time.
3.  A request queue with the chosen [ModbusQueueStrategy](TypeAlias.ModbusQueueStrategy).
4.  A `MasterSession` that matches inbound frames to in-flight
    requests by transaction id (TCP) or strict FIFO (RTU/ASCII).
5.  A global lazy-deletion `TimerHeap` that arms one native
    `setTimeout` per pending exchange under load.

The instance emits decoded frames and framing errors on the protocol
layer's event surface so external observers can log or audit the wire
traffic without touching the internal queue machinery.

Lifecycle notes:

*   A protocol layer is created once in the constructor and lives as long as
    the master instance.
*   The pipeline layer is supplied at construction time and exists for the
    lifetime of the master instance.

## Extends

*   `CompactEventEmitter`<`ModbusMasterEvents`>

## Type Parameters

### P

`P` *extends* `"TCP"` | `"RTU"` | `"ASCII"`

Transport protocol literal — `'TCP'`, `'RTU'`, or `'ASCII'`.

## Constructors

### Constructor

> **new ModbusMaster**<`P`>(`options`): `ModbusMaster`<`P`>

Defined in: [src/master/master.ts:321](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L321)

#### Parameters

##### options

[`ModbusMasterOptions`](Interface.ModbusMasterOptions)<`P`>

Construction options; `protocol` is mandatory,
`queueStrategy` defaults to `'drop-stale'`, `responseTimeout`
defaults to 1000 ms, and `totalTimeout` defaults to `Infinity` (no cap).
Non-standard function codes are registered after construction via
[addCustomFunctionCode](#addcustomfunctioncode).

#### Returns

`ModbusMaster`<`P`>

A new ModbusMaster instance.

`queueStrategy: 'concurrent'` is restricted to TCP at the type level
only; there is no runtime guard. Pairing it with a non-TCP protocol by
bypassing the type system is unsupported — RTU/ASCII have no
transaction id, so concurrent dispatch would have no way to match
responses back to requests.

#### Overrides

`CompactEventEmitter<ModbusMasterEvents>.constructor`

## Properties

### addListener

> **addListener**: <`K`>(`eventName`, `listener`) => `this`

Defined in: [src/utils/compact-event.ts:82](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/utils/compact-event.ts#L82)

Alias for [on](#on).

Register a listener for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

`"frameError"` | `K`

Event name to subscribe to.

##### listener

`K` *extends* `"frameError"` ? `ModbusMasterEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Callback invoked when the event fires.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.addListener`

***

### handleFC17

> **handleFC17**: {(`unit`, `serverIdLength?`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `serverIdLength?`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`ServerId`](Interface.ServerId)>>; }

Defined in: [src/master/master.ts:1584](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1584)

Alias for [reportServerId](#reportserverid).

#### Call Signature

> (`unit`, `serverIdLength?`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 17 — Report Server ID (V1.1b3 §6.13). Queries the slave for its
vendor-specific identification block.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### serverIdLength?

`number`

Number of bytes the slave is expected to use for
`serverId`. Defaults to `1`. The remaining bytes are surfaced as
`additionalData` so legacy multi-byte server IDs can be parsed
without losing the trailing payload.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: ServerId, ... }`.

##### Throws

Same as [readCoils](#readcoils); `Error('Report server ID response too short')`
when the response is too short to contain `serverIdLength` bytes;
`Error('Report server ID length mismatch')` when the embedded byte-count
disagrees with the actual response length.

#### Call Signature

> (`unit`, `serverIdLength?`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`ServerId`](Interface.ServerId)>>

FC 17 — Report Server ID (V1.1b3 §6.13). Queries the slave for its
vendor-specific identification block.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### serverIdLength?

`number`

Number of bytes the slave is expected to use for
`serverId`. Defaults to `1`. The remaining bytes are surfaced as
`additionalData` so legacy multi-byte server IDs can be parsed
without losing the trailing payload.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`ServerId`](Interface.ServerId)>>

Promise resolving to `{ data: ServerId, ... }`.

##### Throws

Same as [readCoils](#readcoils); `Error('Report server ID response too short')`
when the response is too short to contain `serverIdLength` bytes;
`Error('Report server ID length mismatch')` when the embedded byte-count
disagrees with the actual response length.

***

### handleFC22

> **handleFC22**: {(`unit`, `address`, `andMask`, `orMask`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `address`, `andMask`, `orMask`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<{ `andMask`: `number`; `orMask`: `number`; }>>; }

Defined in: [src/master/master.ts:1657](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1657)

Alias for [maskWriteRegister](#maskwriteregister).

#### Call Signature

> (`unit`, `address`, `andMask`, `orMask`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 22 — Mask Write Register (V1.1b3 §6.16). Atomically updates one
holding register: `result = (current AND andMask) OR (orMask AND NOT andMask)`.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register address (0..0xFFFF).

###### andMask

`number`

16-bit AND mask (0..0xFFFF).

###### orMask

`number`

16-bit OR mask (0..0xFFFF).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: { andMask, orMask }, ... }`
echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> (`unit`, `address`, `andMask`, `orMask`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<{ `andMask`: `number`; `orMask`: `number`; }>>

FC 22 — Mask Write Register (V1.1b3 §6.16). Atomically updates one
holding register: `result = (current AND andMask) OR (orMask AND NOT andMask)`.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register address (0..0xFFFF).

###### andMask

`number`

16-bit AND mask (0..0xFFFF).

###### orMask

`number`

16-bit OR mask (0..0xFFFF).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<{ `andMask`: `number`; `orMask`: `number`; }>>

Promise resolving to `{ data: { andMask, orMask }, ... }`
echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

***

### handleFC23

> **handleFC23**: {(`unit`, `read`, `write`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; <`T`>(`unit`, `read`, `write`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>; }

Defined in: [src/master/master.ts:1736](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1736)

Alias for [readAndWriteMultipleRegisters](#readandwritemultipleregisters).

#### Call Signature

> (`unit`, `read`, `write`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 23 — Read/Write Multiple Registers (V1.1b3 §6.17). Atomically
performs a write-then-read against two register windows in one frame.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### read

Read window: `{ address, length }` (length 1..125).

###### address

`number`

###### length

`number`

###### write

Write window: `{ address, value }` where `value` is an
`ArrayLike<number>` of 1..121 registers.

###### address

`number`

###### value

`ArrayLike`<`number`>

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: number[], ... }` containing the
read window values **after** the write has been applied.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> <`T`>(`unit`, `read`, `write`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

FC 23 — Read/Write Multiple Registers (V1.1b3 §6.17). Atomically
performs a write-then-read against two register windows in one frame.

##### Type Parameters

###### T

`T` *extends* `ArrayLike`<`number`> = `ArrayLike`<`number`>

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### read

Read window: `{ address, length }` (length 1..125).

###### address

`number`

###### length

`number`

###### write

Write window: `{ address, value }` where `value` is an
`ArrayLike<number>` of 1..121 registers.

###### address

`number`

###### value

`T`

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

Promise resolving to `{ data: number[], ... }` containing the
read window values **after** the write has been applied.

##### Throws

Same as [readCoils](#readcoils).

***

### handleFC43\_14

> **handleFC43\_14**: {(`unit`, `readDeviceIDCode`, `objectId`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `readDeviceIDCode`, `objectId`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`DeviceIdentification`](Interface.DeviceIdentification)>>; }

Defined in: [src/master/master.ts:1830](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1830)

Alias for [readDeviceIdentification](#readdeviceidentification).

#### Call Signature

> (`unit`, `readDeviceIDCode`, `objectId`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 43 / MEI 14 — Read Device Identification (V1.1b3 §6.21). Queries
the slave's TLV identification table.

The response is parsed into a [DeviceIdentification](Interface.DeviceIdentification) record:
each TLV is unpacked into `{ id, value }` (where `value` is the ASCII
decoding of the byte run), and `moreFollows` / `nextObjectId` are
surfaced verbatim so callers can fragment-walk the table by re-issuing
the call with `objectId = nextObjectId` until `moreFollows === false`.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### readDeviceIDCode

`number`

`1`/`2`/`3` for streaming basic / regular /
extended; `4` for individual access — see `ReadDeviceIDCode`.

###### objectId

`number`

Starting object id (0..0xFF). For streaming
reads, the slave returns objects starting from this id.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: DeviceIdentification, ... }`.

##### Throws

Same as [readCoils](#readcoils); `Error('Read device identification response too short')`
when the response is below the 6-byte MEI header; `Error('Invalid read device identification response')`
when the MEI byte / readDeviceIDCode does not match; `Error('Device identification object count mismatch')`
when the embedded number-of-objects disagrees with the parsed count; and
`Error('Device identification length mismatch')` when the total length
does not match the cumulative TLV body length.

#### Call Signature

> (`unit`, `readDeviceIDCode`, `objectId`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`DeviceIdentification`](Interface.DeviceIdentification)>>

FC 43 / MEI 14 — Read Device Identification (V1.1b3 §6.21). Queries
the slave's TLV identification table.

The response is parsed into a [DeviceIdentification](Interface.DeviceIdentification) record:
each TLV is unpacked into `{ id, value }` (where `value` is the ASCII
decoding of the byte run), and `moreFollows` / `nextObjectId` are
surfaced verbatim so callers can fragment-walk the table by re-issuing
the call with `objectId = nextObjectId` until `moreFollows === false`.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### readDeviceIDCode

`number`

`1`/`2`/`3` for streaming basic / regular /
extended; `4` for individual access — see `ReadDeviceIDCode`.

###### objectId

`number`

Starting object id (0..0xFF). For streaming
reads, the slave returns objects starting from this id.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`DeviceIdentification`](Interface.DeviceIdentification)>>

Promise resolving to `{ data: DeviceIdentification, ... }`.

##### Throws

Same as [readCoils](#readcoils); `Error('Read device identification response too short')`
when the response is below the 6-byte MEI header; `Error('Invalid read device identification response')`
when the MEI byte / readDeviceIDCode does not match; `Error('Device identification object count mismatch')`
when the embedded number-of-objects disagrees with the parsed count; and
`Error('Device identification length mismatch')` when the total length
does not match the cumulative TLV body length.

***

### handleFC8\_0

> **handleFC8\_0**: {(`unit`, `data`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `data`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>; }

Defined in: [src/master/master.ts:1316](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1316)

Alias for [diagnosticsReturnQueryData](#diagnosticsreturnquerydata).

#### Call Signature

> (`unit`, `data`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 8 / Sub-function 0x0000 — Diagnostics: Return Query Data (V1.1b3 §6.8).
Sends a 2-byte sub-function code (`0x0000`) and a 2-byte data value; the
slave echoes both back verbatim. Used for loopback / communication testing.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### data

`number`

16-bit diagnostic data value (0..0xFFFF) sent big-endian.

###### responseTimeout?

`number`

Per-request response-timeout override in milliseconds

*   deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds, or
`Infinity` for no cap on the full cycle.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: number, ... }` where `data` is the
echoed 16-bit value.

##### Throws

Same as [readCoils](#readcoils); `Error('Response echo does not match request')`
when the echoed data does not match the request.

#### Call Signature

> (`unit`, `data`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>

FC 8 / Sub-function 0x0000 — Diagnostics: Return Query Data (V1.1b3 §6.8).
Sends a 2-byte sub-function code (`0x0000`) and a 2-byte data value; the
slave echoes both back verbatim. Used for loopback / communication testing.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### data

`number`

16-bit diagnostic data value (0..0xFFFF) sent big-endian.

###### responseTimeout?

`number`

Per-request response-timeout override in milliseconds

*   deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds, or
`Infinity` for no cap on the full cycle.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>

Promise resolving to `{ data: number, ... }` where `data` is the
echoed 16-bit value.

##### Throws

Same as [readCoils](#readcoils); `Error('Response echo does not match request')`
when the echoed data does not match the request.

***

### queueStrategy

> `readonly` **queueStrategy**: [`ModbusQueueStrategy`](TypeAlias.ModbusQueueStrategy)

Defined in: [src/master/master.ts:235](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L235)

Resolved queue strategy — see [ModbusQueueStrategy](TypeAlias.ModbusQueueStrategy).

***

### removeListener

> **removeListener**: <`K`>(`eventName`, `listener`) => `this`

Defined in: [src/utils/compact-event.ts:84](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/utils/compact-event.ts#L84)

Alias for [off](#off).

Remove a previously registered listener for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

`"frameError"` | `K`

Event name to unsubscribe from.

##### listener

`K` *extends* `"frameError"` ? `ModbusMasterEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Listener reference to remove.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.removeListener`

***

### responseTimeout

> `readonly` **responseTimeout**: `number`

Defined in: [src/master/master.ts:237](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L237)

Default per-request response timeout in milliseconds - deadline for the first response byte.

***

### totalTimeout

> `readonly` **totalTimeout**: `number`

Defined in: [src/master/master.ts:244](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L244)

Default per-request total timeout in milliseconds - hard cap on the full
request/response cycle. `Infinity` means no cap: a response that starts
arriving but never completes will hang indefinitely. Set a finite value to
guarantee termination.

***

### writeFC1

> **writeFC1**: {(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>; }

Defined in: [src/master/master.ts:973](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L973)

Alias for [readCoils](#readcoils) — kept for users that prefer the FC-numeric naming.

#### Call Signature

> (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 1 — Read Coils (V1.1b3 §6.1). Reads `length` discrete coil values
starting at `address`.

##### Parameters

###### unit

`0`

Unit / slave address. Pass `0` for broadcast (no response
awaited; resolves with `void`).

###### address

`number`

Zero-based coil starting address (0..0xFFFF).

###### length

`number`

Number of coils to read (1..2000 per spec).

###### responseTimeout?

`number`

Per-request response-timeout override in milliseconds;
defaults to responseTimeout. Deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds;
defaults to totalTimeout. Hard ceiling on the full cycle;
`Infinity` = no cap.

##### Returns

`Promise`<`void`>

Promise resolving to `{ unit, fc, data, buffer }` where `data`
is a length-`length` `(0 | 1)[]` of 0/1 values.

##### Throws

`Error('Request timed out')` when no response arrives within
`responseTimeout` (or the full cycle exceeds `totalTimeout` when set);
typed [ModbusError](Class.ModbusError) when the slave returns an exception response.

#### Call Signature

> (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>

FC 1 — Read Coils (V1.1b3 §6.1). Reads `length` discrete coil values
starting at `address`.

##### Parameters

###### unit

`number`

Unit / slave address. Pass `0` for broadcast (no response
awaited; resolves with `void`).

###### address

`number`

Zero-based coil starting address (0..0xFFFF).

###### length

`number`

Number of coils to read (1..2000 per spec).

###### responseTimeout?

`number`

Per-request response-timeout override in milliseconds;
defaults to responseTimeout. Deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds;
defaults to totalTimeout. Hard ceiling on the full cycle;
`Infinity` = no cap.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>

Promise resolving to `{ unit, fc, data, buffer }` where `data`
is a length-`length` `(0 | 1)[]` of 0/1 values.

##### Throws

`Error('Request timed out')` when no response arrives within
`responseTimeout` (or the full cycle exceeds `totalTimeout` when set);
typed [ModbusError](Class.ModbusError) when the slave returns an exception response.

***

### writeFC15

> **writeFC15**: {(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; <`T`>(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>; }

Defined in: [src/master/master.ts:1382](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1382)

Alias for [writeMultipleCoils](#writemultiplecoils).

#### Call Signature

> (`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 15 — Write Multiple Coils (V1.1b3 §6.11). Writes a contiguous block
of coil values starting at `address`.

Coil values are bit-packed LSB-first into the request body — the
inline 8-way pack in this method's body matches the 8-way unpack in
`writeFC1Or2` for symmetry.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based coil starting address (0..0xFFFF).

###### value

`ArrayLike`<`0` | `1`>

Coil values to write — `ArrayLike<0 | 1>` where element `i`
is `0` (OFF) or `1` (ON). Length must be 1..1968 per spec.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: value, ... }` (the original input
value, not the wire echo, for caller convenience).

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> <`T`>(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>

FC 15 — Write Multiple Coils (V1.1b3 §6.11). Writes a contiguous block
of coil values starting at `address`.

Coil values are bit-packed LSB-first into the request body — the
inline 8-way pack in this method's body matches the 8-way unpack in
`writeFC1Or2` for symmetry.

##### Type Parameters

###### T

`T` *extends* `ArrayLike`<`0` | `1`> = `ArrayLike`<`0` | `1`>

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based coil starting address (0..0xFFFF).

###### value

`T`

Coil values to write — `ArrayLike<0 | 1>` where element `i`
is `0` (OFF) or `1` (ON). Length must be 1..1968 per spec.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>

Promise resolving to `{ data: value, ... }` (the original input
value, not the wire echo, for caller convenience).

##### Throws

Same as [readCoils](#readcoils).

***

### writeFC16

> **writeFC16**: {(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; <`T`>(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>; }

Defined in: [src/master/master.ts:1501](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1501)

Alias for [writeMultipleRegisters](#writemultipleregisters).

#### Call Signature

> (`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 16 — Write Multiple Registers (V1.1b3 §6.12). Writes a contiguous
block of 16-bit holding-register values starting at `address`.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### value

`ArrayLike`<`number`>

Register values to write as an `ArrayLike<number>` (each
element is a 16-bit word, 0..0xFFFF). Length must be 1..123 per spec.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: value, ... }` (the original input
value; the wire echo is just the address+quantity tuple).

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> <`T`>(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>

FC 16 — Write Multiple Registers (V1.1b3 §6.12). Writes a contiguous
block of 16-bit holding-register values starting at `address`.

##### Type Parameters

###### T

`T` *extends* `ArrayLike`<`number`> = `ArrayLike`<`number`>

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### value

`T`

Register values to write as an `ArrayLike<number>` (each
element is a 16-bit word, 0..0xFFFF). Length must be 1..123 per spec.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>

Promise resolving to `{ data: value, ... }` (the original input
value; the wire echo is just the address+quantity tuple).

##### Throws

Same as [readCoils](#readcoils).

***

### writeFC2

> **writeFC2**: {(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>; }

Defined in: [src/master/master.ts:1012](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1012)

Alias for [readDiscreteInputs](#readdiscreteinputs).

#### Call Signature

> (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 2 — Read Discrete Inputs (V1.1b3 §6.2). Identical request/response
shape to FC 1, against the read-only discrete-input table.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based discrete-input starting address (0..0xFFFF).

###### length

`number`

Number of inputs to read (1..2000).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to a `(0 | 1)[]` of 0/1 values, or `void` for broadcast.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>

FC 2 — Read Discrete Inputs (V1.1b3 §6.2). Identical request/response
shape to FC 1, against the read-only discrete-input table.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based discrete-input starting address (0..0xFFFF).

###### length

`number`

Number of inputs to read (1..2000).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>

Promise resolving to a `(0 | 1)[]` of 0/1 values, or `void` for broadcast.

##### Throws

Same as [readCoils](#readcoils).

***

### writeFC3

> **writeFC3**: {(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>; }

Defined in: [src/master/master.ts:1114](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1114)

Alias for [readHoldingRegisters](#readholdingregisters).

#### Call Signature

> (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 3 — Read Holding Registers (V1.1b3 §6.3). Reads `length` holding
registers starting at `address`.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### length

`number`

Number of registers to read (1..125 per spec).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to a length-`length` `number[]` of 16-bit
register values.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

FC 3 — Read Holding Registers (V1.1b3 §6.3). Reads `length` holding
registers starting at `address`.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### length

`number`

Number of registers to read (1..125 per spec).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

Promise resolving to a length-`length` `number[]` of 16-bit
register values.

##### Throws

Same as [readCoils](#readcoils).

***

### writeFC4

> **writeFC4**: {(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>; }

Defined in: [src/master/master.ts:1149](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1149)

Alias for [readInputRegisters](#readinputregisters).

#### Call Signature

> (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 4 — Read Input Registers (V1.1b3 §6.4). Identical request/response
shape to FC 3, against the read-only input-register table.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### length

`number`

Number of registers to read (1..125).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to a `number[]` of 16-bit register values.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

FC 4 — Read Input Registers (V1.1b3 §6.4). Identical request/response
shape to FC 3, against the read-only input-register table.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### length

`number`

Number of registers to read (1..125).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

Promise resolving to a `number[]` of 16-bit register values.

##### Throws

Same as [readCoils](#readcoils).

***

### writeFC5

> **writeFC5**: {(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`0` | `1`>>; }

Defined in: [src/master/master.ts:1183](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1183)

Alias for [writeSingleCoil](#writesinglecoil).

#### Call Signature

> (`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 5 — Write Single Coil (V1.1b3 §6.5). Sets a single coil to ON / OFF.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based coil address (0..0xFFFF).

###### value

`0` | `1`

Coil state — `0` for OFF (`0x0000` on the wire) or `1` for
ON (`0xFF00`).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: value, ... }` echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> (`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`0` | `1`>>

FC 5 — Write Single Coil (V1.1b3 §6.5). Sets a single coil to ON / OFF.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based coil address (0..0xFFFF).

###### value

`0` | `1`

Coil state — `0` for OFF (`0x0000` on the wire) or `1` for
ON (`0xFF00`).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`0` | `1`>>

Promise resolving to `{ data: value, ... }` echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

***

### writeFC6

> **writeFC6**: {(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>; }

Defined in: [src/master/master.ts:1250](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1250)

Alias for [writeSingleRegister](#writesingleregister).

#### Call Signature

> (`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

FC 6 — Write Single Register (V1.1b3 §6.6). Writes one 16-bit value
into the holding-register table.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register address (0..0xFFFF).

###### value

`number`

Big-endian 16-bit value to write (0..0xFFFF).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: value, ... }` echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> (`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>

FC 6 — Write Single Register (V1.1b3 §6.6). Writes one 16-bit value
into the holding-register table.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register address (0..0xFFFF).

###### value

`number`

Big-endian 16-bit value to write (0..0xFFFF).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>

Promise resolving to `{ data: value, ... }` echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

## Accessors

### destroyed

#### Get Signature

> **get** **destroyed**(): `boolean`

Defined in: [src/master/master.ts:256](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L256)

`true` after [destroy](#destroy) has been called.

##### Returns

`boolean`

***

### transactionId

#### Get Signature

> **get** **transactionId**(): `number`

Defined in: [src/master/master.ts:251](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L251)

The next 16-bit TCP transaction identifier that will be stamped into an
outbound MBAP header. For RTU and ASCII transports the counter is unused
and remains at its initial value.

##### Returns

`number`

## Methods

### addCustomFunctionCode()

> **addCustomFunctionCode**(`cfc`): `void`

Defined in: [src/master/master.ts:2043](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L2043)

Register a custom (non-standard) function code for outbound requests.

For RTU transports the descriptor must also include `determineFrameLength` so the
framing layer can determine the total frame length without buffering.

#### Parameters

##### cfc

`P` *extends* `"RTU"` ? [`CustomFunctionCode`](Interface.CustomFunctionCode) & `object` : [`CustomFunctionCode`](Interface.CustomFunctionCode)

Custom function-code descriptor.

#### Returns

`void`

***

### deleteAccessAuthorizer()

> **deleteAccessAuthorizer**(): `this`

Defined in: [src/master/master.ts:2102](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L2102)

Remove the access-control policy installed by [setAccessAuthorizer](#setaccessauthorizer).

After this call all outbound requests flow through the master without any
access-control gate until a new authorizer is installed.

#### Returns

`this`

`this` for chaining.

***

### destroy()

> **destroy**(): `void`

Defined in: [src/master/master.ts:2114](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L2114)

Destroy the master and cancel all pending activity.

After this call the instance is unusable: pending queue entries and
in-flight exchanges are rejected with `Error('Master has been destroyed')`,
timers are cleared, and listeners are removed.

#### Returns

`void`

***

### diagnosticsReturnQueryData()

#### Call Signature

> **diagnosticsReturnQueryData**(`unit`, `data`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1333](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1333)

FC 8 / Sub-function 0x0000 — Diagnostics: Return Query Data (V1.1b3 §6.8).
Sends a 2-byte sub-function code (`0x0000`) and a 2-byte data value; the
slave echoes both back verbatim. Used for loopback / communication testing.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### data

`number`

16-bit diagnostic data value (0..0xFFFF) sent big-endian.

###### responseTimeout?

`number`

Per-request response-timeout override in milliseconds

*   deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds, or
`Infinity` for no cap on the full cycle.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: number, ... }` where `data` is the
echoed 16-bit value.

##### Throws

Same as [readCoils](#readcoils); `Error('Response echo does not match request')`
when the echoed data does not match the request.

#### Call Signature

> **diagnosticsReturnQueryData**(`unit`, `data`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>

Defined in: [src/master/master.ts:1334](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1334)

FC 8 / Sub-function 0x0000 — Diagnostics: Return Query Data (V1.1b3 §6.8).
Sends a 2-byte sub-function code (`0x0000`) and a 2-byte data value; the
slave echoes both back verbatim. Used for loopback / communication testing.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### data

`number`

16-bit diagnostic data value (0..0xFFFF) sent big-endian.

###### responseTimeout?

`number`

Per-request response-timeout override in milliseconds

*   deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds, or
`Infinity` for no cap on the full cycle.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>

Promise resolving to `{ data: number, ... }` where `data` is the
echoed 16-bit value.

##### Throws

Same as [readCoils](#readcoils); `Error('Response echo does not match request')`
when the echoed data does not match the request.

***

### emit()

> `protected` **emit**<`K`>(`eventName`, ...`args`): `boolean`

Defined in: [src/utils/compact-event.ts:179](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/utils/compact-event.ts#L179)

Synchronously invoke all listeners for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

`"frameError"` | `K`

Event name to emit.

##### args

...`K` *extends* `"frameError"` ? `ModbusMasterEvents`\[`K`] : `never`

Arguments passed to each listener.

#### Returns

`boolean`

`true` if listeners were registered, `false` otherwise.

#### Inherited from

`CompactEventEmitter.emit`

***

### emitLazy()

> `protected` **emitLazy**<`K`>(`eventName`, `payloadFactory`): `boolean`

Defined in: [src/utils/compact-event.ts:265](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/utils/compact-event.ts#L265)

Emit a single-argument event, but only compute the payload if listeners
are registered.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

`"frameError"` | `K`

Event name to emit.

##### payloadFactory

() => `K` *extends* `"frameError"` ? `ModbusMasterEvents`\[`K`] : `never`\[`0`]

Factory called once when at least one listener exists.

#### Returns

`boolean`

`true` if listeners were registered, `false` otherwise.

#### Inherited from

`CompactEventEmitter.emitLazy`

***

### maskWriteRegister()

#### Call Signature

> **maskWriteRegister**(`unit`, `address`, `andMask`, `orMask`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1674](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1674)

FC 22 — Mask Write Register (V1.1b3 §6.16). Atomically updates one
holding register: `result = (current AND andMask) OR (orMask AND NOT andMask)`.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register address (0..0xFFFF).

###### andMask

`number`

16-bit AND mask (0..0xFFFF).

###### orMask

`number`

16-bit OR mask (0..0xFFFF).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: { andMask, orMask }, ... }`
echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> **maskWriteRegister**(`unit`, `address`, `andMask`, `orMask`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<{ `andMask`: `number`; `orMask`: `number`; }>>

Defined in: [src/master/master.ts:1682](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1682)

FC 22 — Mask Write Register (V1.1b3 §6.16). Atomically updates one
holding register: `result = (current AND andMask) OR (orMask AND NOT andMask)`.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register address (0..0xFFFF).

###### andMask

`number`

16-bit AND mask (0..0xFFFF).

###### orMask

`number`

16-bit OR mask (0..0xFFFF).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<{ `andMask`: `number`; `orMask`: `number`; }>>

Promise resolving to `{ data: { andMask, orMask }, ... }`
echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

***

### off()

> **off**<`K`>(`eventName`, `listener`): `this`

Defined in: [src/utils/compact-event.ts:139](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/utils/compact-event.ts#L139)

Remove a previously registered listener for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

`"frameError"` | `K`

Event name to unsubscribe from.

##### listener

`K` *extends* `"frameError"` ? `ModbusMasterEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Listener reference to remove.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.off`

***

### on()

> **on**<`K`>(`eventName`, `listener`): `this`

Defined in: [src/utils/compact-event.ts:101](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/utils/compact-event.ts#L101)

Register a listener for `eventName`.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

`"frameError"` | `K`

Event name to subscribe to.

##### listener

`K` *extends* `"frameError"` ? `ModbusMasterEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Callback invoked when the event fires.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.on`

***

### once()

> **once**<`K`>(`eventName`, `listener`): `this`

Defined in: [src/utils/compact-event.ts:121](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/utils/compact-event.ts#L121)

Register a one-time listener for `eventName`.

The listener is removed automatically before it is invoked.

#### Type Parameters

##### K

`K`

Candidate event key inferred from the typed map.

#### Parameters

##### eventName

`"frameError"` | `K`

Event name to subscribe to.

##### listener

`K` *extends* `"frameError"` ? `ModbusMasterEvents`\[`K`] *extends* `unknown`\[] ? (...`args`) => `void` : `never` : `never`

Callback invoked when the event fires.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.once`

***

### readAndWriteMultipleRegisters()

#### Call Signature

> **readAndWriteMultipleRegisters**(`unit`, `read`, `write`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1753](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1753)

FC 23 — Read/Write Multiple Registers (V1.1b3 §6.17). Atomically
performs a write-then-read against two register windows in one frame.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### read

Read window: `{ address, length }` (length 1..125).

###### address

`number`

###### length

`number`

###### write

Write window: `{ address, value }` where `value` is an
`ArrayLike<number>` of 1..121 registers.

###### address

`number`

###### value

`ArrayLike`<`number`>

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: number[], ... }` containing the
read window values **after** the write has been applied.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> **readAndWriteMultipleRegisters**<`T`>(`unit`, `read`, `write`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

Defined in: [src/master/master.ts:1760](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1760)

FC 23 — Read/Write Multiple Registers (V1.1b3 §6.17). Atomically
performs a write-then-read against two register windows in one frame.

##### Type Parameters

###### T

`T` *extends* `ArrayLike`<`number`> = `ArrayLike`<`number`>

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### read

Read window: `{ address, length }` (length 1..125).

###### address

`number`

###### length

`number`

###### write

Write window: `{ address, value }` where `value` is an
`ArrayLike<number>` of 1..121 registers.

###### address

`number`

###### value

`T`

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

Promise resolving to `{ data: number[], ... }` containing the
read window values **after** the write has been applied.

##### Throws

Same as [readCoils](#readcoils).

***

### readCoils()

#### Call Signature

> **readCoils**(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:993](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L993)

FC 1 — Read Coils (V1.1b3 §6.1). Reads `length` discrete coil values
starting at `address`.

##### Parameters

###### unit

`0`

Unit / slave address. Pass `0` for broadcast (no response
awaited; resolves with `void`).

###### address

`number`

Zero-based coil starting address (0..0xFFFF).

###### length

`number`

Number of coils to read (1..2000 per spec).

###### responseTimeout?

`number`

Per-request response-timeout override in milliseconds;
defaults to responseTimeout. Deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds;
defaults to totalTimeout. Hard ceiling on the full cycle;
`Infinity` = no cap.

##### Returns

`Promise`<`void`>

Promise resolving to `{ unit, fc, data, buffer }` where `data`
is a length-`length` `(0 | 1)[]` of 0/1 values.

##### Throws

`Error('Request timed out')` when no response arrives within
`responseTimeout` (or the full cycle exceeds `totalTimeout` when set);
typed [ModbusError](Class.ModbusError) when the slave returns an exception response.

#### Call Signature

> **readCoils**(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>

Defined in: [src/master/master.ts:994](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L994)

FC 1 — Read Coils (V1.1b3 §6.1). Reads `length` discrete coil values
starting at `address`.

##### Parameters

###### unit

`number`

Unit / slave address. Pass `0` for broadcast (no response
awaited; resolves with `void`).

###### address

`number`

Zero-based coil starting address (0..0xFFFF).

###### length

`number`

Number of coils to read (1..2000 per spec).

###### responseTimeout?

`number`

Per-request response-timeout override in milliseconds;
defaults to responseTimeout. Deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds;
defaults to totalTimeout. Hard ceiling on the full cycle;
`Infinity` = no cap.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>

Promise resolving to `{ unit, fc, data, buffer }` where `data`
is a length-`length` `(0 | 1)[]` of 0/1 values.

##### Throws

`Error('Request timed out')` when no response arrives within
`responseTimeout` (or the full cycle exceeds `totalTimeout` when set);
typed [ModbusError](Class.ModbusError) when the slave returns an exception response.

***

### readDeviceIdentification()

#### Call Signature

> **readDeviceIdentification**(`unit`, `readDeviceIDCode`, `objectId`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1858](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1858)

FC 43 / MEI 14 — Read Device Identification (V1.1b3 §6.21). Queries
the slave's TLV identification table.

The response is parsed into a [DeviceIdentification](Interface.DeviceIdentification) record:
each TLV is unpacked into `{ id, value }` (where `value` is the ASCII
decoding of the byte run), and `moreFollows` / `nextObjectId` are
surfaced verbatim so callers can fragment-walk the table by re-issuing
the call with `objectId = nextObjectId` until `moreFollows === false`.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### readDeviceIDCode

`number`

`1`/`2`/`3` for streaming basic / regular /
extended; `4` for individual access — see `ReadDeviceIDCode`.

###### objectId

`number`

Starting object id (0..0xFF). For streaming
reads, the slave returns objects starting from this id.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: DeviceIdentification, ... }`.

##### Throws

Same as [readCoils](#readcoils); `Error('Read device identification response too short')`
when the response is below the 6-byte MEI header; `Error('Invalid read device identification response')`
when the MEI byte / readDeviceIDCode does not match; `Error('Device identification object count mismatch')`
when the embedded number-of-objects disagrees with the parsed count; and
`Error('Device identification length mismatch')` when the total length
does not match the cumulative TLV body length.

#### Call Signature

> **readDeviceIdentification**(`unit`, `readDeviceIDCode`, `objectId`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`DeviceIdentification`](Interface.DeviceIdentification)>>

Defined in: [src/master/master.ts:1865](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1865)

FC 43 / MEI 14 — Read Device Identification (V1.1b3 §6.21). Queries
the slave's TLV identification table.

The response is parsed into a [DeviceIdentification](Interface.DeviceIdentification) record:
each TLV is unpacked into `{ id, value }` (where `value` is the ASCII
decoding of the byte run), and `moreFollows` / `nextObjectId` are
surfaced verbatim so callers can fragment-walk the table by re-issuing
the call with `objectId = nextObjectId` until `moreFollows === false`.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### readDeviceIDCode

`number`

`1`/`2`/`3` for streaming basic / regular /
extended; `4` for individual access — see `ReadDeviceIDCode`.

###### objectId

`number`

Starting object id (0..0xFF). For streaming
reads, the slave returns objects starting from this id.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`DeviceIdentification`](Interface.DeviceIdentification)>>

Promise resolving to `{ data: DeviceIdentification, ... }`.

##### Throws

Same as [readCoils](#readcoils); `Error('Read device identification response too short')`
when the response is below the 6-byte MEI header; `Error('Invalid read device identification response')`
when the MEI byte / readDeviceIDCode does not match; `Error('Device identification object count mismatch')`
when the embedded number-of-objects disagrees with the parsed count; and
`Error('Device identification length mismatch')` when the total length
does not match the cumulative TLV body length.

***

### readDiscreteInputs()

#### Call Signature

> **readDiscreteInputs**(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1027](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1027)

FC 2 — Read Discrete Inputs (V1.1b3 §6.2). Identical request/response
shape to FC 1, against the read-only discrete-input table.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based discrete-input starting address (0..0xFFFF).

###### length

`number`

Number of inputs to read (1..2000).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to a `(0 | 1)[]` of 0/1 values, or `void` for broadcast.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> **readDiscreteInputs**(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>

Defined in: [src/master/master.ts:1028](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1028)

FC 2 — Read Discrete Inputs (V1.1b3 §6.2). Identical request/response
shape to FC 1, against the read-only discrete-input table.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based discrete-input starting address (0..0xFFFF).

###### length

`number`

Number of inputs to read (1..2000).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>

Promise resolving to a `(0 | 1)[]` of 0/1 values, or `void` for broadcast.

##### Throws

Same as [readCoils](#readcoils).

***

### readHoldingRegisters()

#### Call Signature

> **readHoldingRegisters**(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1130](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1130)

FC 3 — Read Holding Registers (V1.1b3 §6.3). Reads `length` holding
registers starting at `address`.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### length

`number`

Number of registers to read (1..125 per spec).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to a length-`length` `number[]` of 16-bit
register values.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> **readHoldingRegisters**(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

Defined in: [src/master/master.ts:1131](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1131)

FC 3 — Read Holding Registers (V1.1b3 §6.3). Reads `length` holding
registers starting at `address`.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### length

`number`

Number of registers to read (1..125 per spec).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

Promise resolving to a length-`length` `number[]` of 16-bit
register values.

##### Throws

Same as [readCoils](#readcoils).

***

### readInputRegisters()

#### Call Signature

> **readInputRegisters**(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1164](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1164)

FC 4 — Read Input Registers (V1.1b3 §6.4). Identical request/response
shape to FC 3, against the read-only input-register table.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### length

`number`

Number of registers to read (1..125).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to a `number[]` of 16-bit register values.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> **readInputRegisters**(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

Defined in: [src/master/master.ts:1165](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1165)

FC 4 — Read Input Registers (V1.1b3 §6.4). Identical request/response
shape to FC 3, against the read-only input-register table.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### length

`number`

Number of registers to read (1..125).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`\[]>>

Promise resolving to a `number[]` of 16-bit register values.

##### Throws

Same as [readCoils](#readcoils).

***

### removeAllCustomFunctionCodes()

> **removeAllCustomFunctionCodes**(): `void`

Defined in: [src/master/master.ts:2061](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L2061)

Remove all custom function codes registered on this master.

#### Returns

`void`

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: [src/utils/compact-event.ts:162](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/utils/compact-event.ts#L162)

Remove all listeners for a specific event, or for all events.

#### Parameters

##### event?

`unknown`

Optional event name. When omitted, every listener is cleared.

#### Returns

`this`

`this` for chaining.

#### Inherited from

`CompactEventEmitter.removeAllListeners`

***

### removeCustomFunctionCode()

> **removeCustomFunctionCode**(`fc`): `void`

Defined in: [src/master/master.ts:2056](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L2056)

Unregister a previously added custom function code.

#### Parameters

##### fc

`number`

Function code byte to remove.

#### Returns

`void`

***

### reportServerId()

#### Call Signature

> **reportServerId**(`unit`, `serverIdLength?`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1604](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1604)

FC 17 — Report Server ID (V1.1b3 §6.13). Queries the slave for its
vendor-specific identification block.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### serverIdLength?

`number`

Number of bytes the slave is expected to use for
`serverId`. Defaults to `1`. The remaining bytes are surfaced as
`additionalData` so legacy multi-byte server IDs can be parsed
without losing the trailing payload.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: ServerId, ... }`.

##### Throws

Same as [readCoils](#readcoils); `Error('Report server ID response too short')`
when the response is too short to contain `serverIdLength` bytes;
`Error('Report server ID length mismatch')` when the embedded byte-count
disagrees with the actual response length.

#### Call Signature

> **reportServerId**(`unit`, `serverIdLength?`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`ServerId`](Interface.ServerId)>>

Defined in: [src/master/master.ts:1605](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1605)

FC 17 — Report Server ID (V1.1b3 §6.13). Queries the slave for its
vendor-specific identification block.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### serverIdLength?

`number`

Number of bytes the slave is expected to use for
`serverId`. Defaults to `1`. The remaining bytes are surfaced as
`additionalData` so legacy multi-byte server IDs can be parsed
without losing the trailing payload.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<[`ServerId`](Interface.ServerId)>>

Promise resolving to `{ data: ServerId, ... }`.

##### Throws

Same as [readCoils](#readcoils); `Error('Report server ID response too short')`
when the response is too short to contain `serverIdLength` bytes;
`Error('Report server ID length mismatch')` when the embedded byte-count
disagrees with the actual response length.

***

### sendCustomFC()

#### Call Signature

> **sendCustomFC**(`unit`, `fc`, `data`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1987](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1987)

Issue a request against a custom (non-standard) function code.

The FC must already be registered via [addCustomFunctionCode](#addcustomfunctioncode) on
the master — otherwise the queue layer rejects the call with
`Error('Unsupported function code 0x..')`.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### fc

`number`

Custom function-code byte.

###### data

`Buffer`<`ArrayBufferLike`> | `number`\[]

Request PDU payload (bytes after FC, before checksum).
Accepts a `Buffer` for arbitrary bytes, or a `number[]` for a
word-oriented payload that will be encoded big-endian.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to the raw response PDU `Buffer` (no FC,
no checksum) — caller is responsible for parsing the body.

##### Throws

`Error('Request timed out')` when no response arrives within `responseTimeout`
(or the full cycle exceeds `totalTimeout` when set); typed [ModbusError](Class.ModbusError) when
the slave returns an exception response.

#### Call Signature

> **sendCustomFC**(`unit`, `fc`, `data`, `responseTimeout?`, `totalTimeout?`): `Promise`<`Buffer`<`ArrayBufferLike`>>

Defined in: [src/master/master.ts:1988](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1988)

Issue a request against a custom (non-standard) function code.

The FC must already be registered via [addCustomFunctionCode](#addcustomfunctioncode) on
the master — otherwise the queue layer rejects the call with
`Error('Unsupported function code 0x..')`.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### fc

`number`

Custom function-code byte.

###### data

`Buffer`<`ArrayBufferLike`> | `number`\[]

Request PDU payload (bytes after FC, before checksum).
Accepts a `Buffer` for arbitrary bytes, or a `number[]` for a
word-oriented payload that will be encoded big-endian.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`Buffer`<`ArrayBufferLike`>>

Promise resolving to the raw response PDU `Buffer` (no FC,
no checksum) — caller is responsible for parsing the body.

##### Throws

`Error('Request timed out')` when no response arrives within `responseTimeout`
(or the full cycle exceeds `totalTimeout` when set); typed [ModbusError](Class.ModbusError) when
the slave returns an exception response.

***

### setAccessAuthorizer()

> **setAccessAuthorizer**(`authorizer`): `this`

Defined in: [src/master/master.ts:2089](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L2089)

Install an access-control policy on the master.

The policy is evaluated for every outbound request:

*   `checkUnit` and `checkAddress` are evaluated in `_send`, before
    queue insertion, so rejected requests fail fast and never enter the queue.
*   `checkRuntime` is evaluated in `_exchange`, after the queue drains but
    before any wire I/O.

Requests that fail any gate are rejected locally and never sent to the
transport.

#### Parameters

##### authorizer

[`AccessAuthorizer`](Interface.AccessAuthorizer)

The policy to enforce. Omit a hook to disable that gate.

#### Returns

`this`

`this` for chaining.

#### Example

```ts
master.setAccessAuthorizer({
  checkUnit: (unit) => unit === 1,
  checkAddress: (_unit, table, [start, end]) =>
    table === 'holdingRegisters' && start >= 0 && end < 100,
});
```

***

### writeMultipleCoils()

#### Call Signature

> **writeMultipleCoils**(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1403](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1403)

FC 15 — Write Multiple Coils (V1.1b3 §6.11). Writes a contiguous block
of coil values starting at `address`.

Coil values are bit-packed LSB-first into the request body — the
inline 8-way pack in this method's body matches the 8-way unpack in
`writeFC1Or2` for symmetry.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based coil starting address (0..0xFFFF).

###### value

`ArrayLike`<`0` | `1`>

Coil values to write — `ArrayLike<0 | 1>` where element `i`
is `0` (OFF) or `1` (ON). Length must be 1..1968 per spec.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: value, ... }` (the original input
value, not the wire echo, for caller convenience).

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> **writeMultipleCoils**<`T`>(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>

Defined in: [src/master/master.ts:1410](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1410)

FC 15 — Write Multiple Coils (V1.1b3 §6.11). Writes a contiguous block
of coil values starting at `address`.

Coil values are bit-packed LSB-first into the request body — the
inline 8-way pack in this method's body matches the 8-way unpack in
`writeFC1Or2` for symmetry.

##### Type Parameters

###### T

`T` *extends* `ArrayLike`<`0` | `1`> = `ArrayLike`<`0` | `1`>

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based coil starting address (0..0xFFFF).

###### value

`T`

Coil values to write — `ArrayLike<0 | 1>` where element `i`
is `0` (OFF) or `1` (ON). Length must be 1..1968 per spec.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>

Promise resolving to `{ data: value, ... }` (the original input
value, not the wire echo, for caller convenience).

##### Throws

Same as [readCoils](#readcoils).

***

### writeMultipleRegisters()

#### Call Signature

> **writeMultipleRegisters**(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1518](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1518)

FC 16 — Write Multiple Registers (V1.1b3 §6.12). Writes a contiguous
block of 16-bit holding-register values starting at `address`.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### value

`ArrayLike`<`number`>

Register values to write as an `ArrayLike<number>` (each
element is a 16-bit word, 0..0xFFFF). Length must be 1..123 per spec.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: value, ... }` (the original input
value; the wire echo is just the address+quantity tuple).

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> **writeMultipleRegisters**<`T`>(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>

Defined in: [src/master/master.ts:1525](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1525)

FC 16 — Write Multiple Registers (V1.1b3 §6.12). Writes a contiguous
block of 16-bit holding-register values starting at `address`.

##### Type Parameters

###### T

`T` *extends* `ArrayLike`<`number`> = `ArrayLike`<`number`>

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register starting address (0..0xFFFF).

###### value

`T`

Register values to write as an `ArrayLike<number>` (each
element is a 16-bit word, 0..0xFFFF). Length must be 1..123 per spec.

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`T`>>

Promise resolving to `{ data: value, ... }` (the original input
value; the wire echo is just the address+quantity tuple).

##### Throws

Same as [readCoils](#readcoils).

***

### writeSingleCoil()

#### Call Signature

> **writeSingleCoil**(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1198](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1198)

FC 5 — Write Single Coil (V1.1b3 §6.5). Sets a single coil to ON / OFF.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based coil address (0..0xFFFF).

###### value

`0` | `1`

Coil state — `0` for OFF (`0x0000` on the wire) or `1` for
ON (`0xFF00`).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: value, ... }` echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> **writeSingleCoil**(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`0` | `1`>>

Defined in: [src/master/master.ts:1199](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1199)

FC 5 — Write Single Coil (V1.1b3 §6.5). Sets a single coil to ON / OFF.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based coil address (0..0xFFFF).

###### value

`0` | `1`

Coil state — `0` for OFF (`0x0000` on the wire) or `1` for
ON (`0xFF00`).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`0` | `1`>>

Promise resolving to `{ data: value, ... }` echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

***

### writeSingleRegister()

#### Call Signature

> **writeSingleRegister**(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>

Defined in: [src/master/master.ts:1265](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1265)

FC 6 — Write Single Register (V1.1b3 §6.6). Writes one 16-bit value
into the holding-register table.

##### Parameters

###### unit

`0`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register address (0..0xFFFF).

###### value

`number`

Big-endian 16-bit value to write (0..0xFFFF).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<`void`>

Promise resolving to `{ data: value, ... }` echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).

#### Call Signature

> **writeSingleRegister**(`unit`, `address`, `value`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>

Defined in: [src/master/master.ts:1266](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/master/master.ts#L1266)

FC 6 — Write Single Register (V1.1b3 §6.6). Writes one 16-bit value
into the holding-register table.

##### Parameters

###### unit

`number`

Unit / slave address; `0` = broadcast.

###### address

`number`

Zero-based register address (0..0xFFFF).

###### value

`number`

Big-endian 16-bit value to write (0..0xFFFF).

###### responseTimeout?

`number`

Per-request response-timeout override (ms) - deadline
for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override (ms), or `Infinity`
for no cap on the full cycle; omit to inherit the instance default.

##### Returns

`Promise`<[`ModbusResponse`](Interface.ModbusResponse)<`number`>>

Promise resolving to `{ data: value, ... }` echoed from the slave.

##### Throws

Same as [readCoils](#readcoils).
