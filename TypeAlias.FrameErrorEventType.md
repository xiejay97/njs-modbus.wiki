# Type Alias: FrameErrorEventType

> **FrameErrorEventType** = `"hex_character_invalid"` | `"lrc_check_failed"` | `"frame_too_long"` | `"frame_length_insufficient"` | `"frame_length_invalid"` | `"t3.5_timeout"` | `"t1.5_timeout"` | `"protocol_id_invalid"`

Defined in: [src/layers/protocol/types.ts:20](https://github.com/xiejay97/njs-modbus/blob/fd690b15583607b0bc3588d7abcf9b505b2707ee/src/layers/protocol/types.ts#L20)

Discriminant for [FrameErrorEvent](Interface.FrameErrorEvent) describing why a frame was rejected by
a protocol framing layer.
