# Type Alias: FrameErrorEventType

> **FrameErrorEventType** = `"hex_character_invalid"` | `"lrc_check_failed"` | `"frame_too_long"` | `"frame_length_insufficient"` | `"frame_length_invalid"` | `"t3.5_timeout"` | `"t1.5_timeout"` | `"protocol_id_invalid"`

Defined in: [src/layers/protocol/types.ts:20](https://github.com/xiejay97/njs-modbus/blob/2015e2265c6ba71b749a8ae708c9f46fbe9ce650/src/layers/protocol/types.ts#L20)

Discriminant for [FrameErrorEvent](Interface.FrameErrorEvent) describing why a frame was rejected by
a protocol framing layer.
