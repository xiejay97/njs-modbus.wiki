# Interface: PipelineFaultEvent

Defined in: [src/slave/types.ts:338](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L338)

Payload emitted with the `pipelineFault` event when the slave has produced a
response but the underlying pipeline layer could not transmit it.

## Properties

### data

> **data**: `Buffer`

Defined in: [src/slave/types.ts:361](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L361)

Snapshot of the request PDU payload that triggered the attempted response.
This is a copy of the original bytes and is safe to inspect or log.

***

### error

> **error**: `Error`

Defined in: [src/slave/types.ts:370](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L370)

The error returned by the pipeline layer's write operation.

***

### fc

> **fc**: `number`

Defined in: [src/slave/types.ts:355](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L355)

Modbus function code byte (0..255).

***

### message

> **message**: `string`

Defined in: [src/slave/types.ts:346](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L346)

Human-readable description of the failure; sufficient to diagnose the
problem without inspecting [data](#data) / [responseRaw](#responseraw).

***

### responseRaw

> **responseRaw**: `Buffer`

Defined in: [src/slave/types.ts:367](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L367)

The raw, encoded response frame that the pipeline layer failed to write.
This is the exact buffer passed to the pipeline layer's write operation.

***

### transaction?

> `optional` **transaction?**: `number`

Defined in: [src/slave/types.ts:349](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L349)

TCP MBAP transaction identifier (big-endian, 16-bit), when available.

***

### type

> **type**: `"write_failed"`

Defined in: [src/slave/types.ts:340](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L340)

Fault classification; see [PipelineFaultEventType](TypeAlias.PipelineFaultEventType).

***

### unit

> **unit**: `number`

Defined in: [src/slave/types.ts:352](https://github.com/xiejay97/njs-modbus/blob/28878dac452704bbb9ad79cb9c9fac88513cdcf0/src/slave/types.ts#L352)

Modbus unit/slave address byte (0..247).
