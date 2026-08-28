# Class: ModbusMaster\<P>

Defined in: [src/master/master.ts:233](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L233)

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

Defined in: [src/master/master.ts:321](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L321)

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

Defined in: [src/utils/compact-event.ts:82](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/utils/compact-event.ts#L82)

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

Defined in: [src/master/master.ts:1590](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1590)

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

Defined in: [src/master/master.ts:1663](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1663)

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

Defined in: [src/master/master.ts:1742](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1742)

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

Defined in: [src/master/master.ts:1836](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1836)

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

Defined in: [src/master/master.ts:1322](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1322)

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

Defined in: [src/master/master.ts:235](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L235)

Resolved queue strategy — see [ModbusQueueStrategy](TypeAlias.ModbusQueueStrategy).

***

### removeListener

> **removeListener**: <`K`>(`eventName`, `listener`) => `this`

Defined in: [src/utils/compact-event.ts:84](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/utils/compact-event.ts#L84)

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

Defined in: [src/master/master.ts:237](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L237)

Default per-request response timeout in milliseconds - deadline for the first response byte.

***

### totalTimeout

> `readonly` **totalTimeout**: `number`

Defined in: [src/master/master.ts:244](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L244)

Default per-request total timeout in milliseconds - hard cap on the full
request/response cycle. `Infinity` means no cap: a response that starts
arriving but never completes will hang indefinitely. Set a finite value to
guarantee termination.

***

### writeFC1

> **writeFC1**: {(`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<`void`>; (`unit`, `address`, `length`, `responseTimeout?`, `totalTimeout?`): `Promise`<[`ModbusResponse`](Interface.ModbusResponse)<(`0` | `1`)\[]>>; }

Defined in: [src/master/master.ts:979](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L979)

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
defaults to [responseTimeout](#writefc1). Deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds;
defaults to [totalTimeout](#writefc1). Hard ceiling on the full cycle;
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
defaults to [responseTimeout](#writefc1). Deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds;
defaults to [totalTimeout](#writefc1). Hard ceiling on the full cycle;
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

Defined in: [src/master/master.ts:1388](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1388)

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

Defined in: [src/master/master.ts:1507](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1507)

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

Defined in: [src/master/master.ts:1018](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1018)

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

Defined in: [src/master/master.ts:1120](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1120)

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

Defined in: [src/master/master.ts:1155](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1155)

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

Defined in: [src/master/master.ts:1189](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1189)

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

Defined in: [src/master/master.ts:1256](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1256)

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

Defined in: [src/master/master.ts:256](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L256)

`true` after [destroy](#destroy) has been called.

##### Returns

`boolean`

***

### transactionId

#### Get Signature

> **get** **transactionId**(): `number`

Defined in: [src/master/master.ts:251](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L251)

The next 16-bit TCP transaction identifier that will be stamped into an
outbound MBAP header. For RTU and ASCII transports the counter is unused
and remains at its initial value.

##### Returns

`number`

## Methods

### addCustomFunctionCode()

> **addCustomFunctionCode**(`cfc`): `void`

Defined in: [src/master/master.ts:2049](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L2049)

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

Defined in: [src/master/master.ts:2108](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L2108)

Remove the access-control policy installed by [setAccessAuthorizer](#setaccessauthorizer).

After this call all outbound requests flow through the master without any
access-control gate until a new authorizer is installed.

#### Returns

`this`

`this` for chaining.

***

### destroy()

> **destroy**(): `void`

Defined in: [src/master/master.ts:2120](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L2120)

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

Defined in: [src/master/master.ts:1339](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1339)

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

Defined in: [src/master/master.ts:1340](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1340)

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

Defined in: [src/utils/compact-event.ts:179](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/utils/compact-event.ts#L179)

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

Defined in: [src/utils/compact-event.ts:265](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/utils/compact-event.ts#L265)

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

Defined in: [src/master/master.ts:1680](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1680)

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

Defined in: [src/master/master.ts:1688](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1688)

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

Defined in: [src/utils/compact-event.ts:139](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/utils/compact-event.ts#L139)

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

Defined in: [src/utils/compact-event.ts:101](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/utils/compact-event.ts#L101)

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

Defined in: [src/utils/compact-event.ts:121](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/utils/compact-event.ts#L121)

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

Defined in: [src/master/master.ts:1759](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1759)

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

Defined in: [src/master/master.ts:1766](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1766)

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

Defined in: [src/master/master.ts:999](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L999)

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
defaults to [responseTimeout](#writefc1). Deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds;
defaults to [totalTimeout](#writefc1). Hard ceiling on the full cycle;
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

Defined in: [src/master/master.ts:1000](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1000)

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
defaults to [responseTimeout](#writefc1). Deadline for the first response byte.

###### totalTimeout?

`number`

Per-request total-timeout override in milliseconds;
defaults to [totalTimeout](#writefc1). Hard ceiling on the full cycle;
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

Defined in: [src/master/master.ts:1864](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1864)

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

Defined in: [src/master/master.ts:1871](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1871)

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

Defined in: [src/master/master.ts:1033](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1033)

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

Defined in: [src/master/master.ts:1034](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1034)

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

Defined in: [src/master/master.ts:1136](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1136)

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

Defined in: [src/master/master.ts:1137](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1137)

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

Defined in: [src/master/master.ts:1170](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1170)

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

Defined in: [src/master/master.ts:1171](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1171)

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

Defined in: [src/master/master.ts:2067](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L2067)

Remove all custom function codes registered on this master.

#### Returns

`void`

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: [src/utils/compact-event.ts:162](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/utils/compact-event.ts#L162)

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

Defined in: [src/master/master.ts:2062](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L2062)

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

Defined in: [src/master/master.ts:1610](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1610)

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

Defined in: [src/master/master.ts:1611](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1611)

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

Defined in: [src/master/master.ts:1993](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1993)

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

Defined in: [src/master/master.ts:1994](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1994)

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

Defined in: [src/master/master.ts:2095](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L2095)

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

Defined in: [src/master/master.ts:1409](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1409)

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

Defined in: [src/master/master.ts:1416](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1416)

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

Defined in: [src/master/master.ts:1524](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1524)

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

Defined in: [src/master/master.ts:1531](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1531)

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

Defined in: [src/master/master.ts:1204](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1204)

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

Defined in: [src/master/master.ts:1205](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1205)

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

Defined in: [src/master/master.ts:1271](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1271)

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

Defined in: [src/master/master.ts:1272](https://github.com/xiejay97/njs-modbus/blob/fedb7264e677696b11ba33f91be568f45e753e88/src/master/master.ts#L1272)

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
