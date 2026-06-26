# Enumeration: FunctionCode

Defined in: [src/vars.ts:23](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L23)

Standard Modbus function codes (V1.1b3 §6).

Values are the wire-byte that follows the unit / MBAP header. Bit 0x80 is
reserved as the exception flag (see `EXCEPTION_OFFSET`); function
codes never overlap with the exception space.

## Enumeration Members

### DIAGNOSTICS

> **DIAGNOSTICS**: `8`

Defined in: [src/vars.ts:37](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L37)

FC 8 — Diagnostics.

***

### MASK\_WRITE\_REGISTER

> **MASK\_WRITE\_REGISTER**: `22`

Defined in: [src/vars.ts:45](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L45)

FC 22 — Mask Write Register.

***

### READ\_COILS

> **READ\_COILS**: `1`

Defined in: [src/vars.ts:25](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L25)

FC 1 — Read Coils.

***

### READ\_DEVICE\_IDENTIFICATION

> **READ\_DEVICE\_IDENTIFICATION**: `43`

Defined in: [src/vars.ts:49](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L49)

FC 43 — Read Device Identification.

***

### READ\_DISCRETE\_INPUTS

> **READ\_DISCRETE\_INPUTS**: `2`

Defined in: [src/vars.ts:27](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L27)

FC 2 — Read Discrete Inputs.

***

### READ\_HOLDING\_REGISTERS

> **READ\_HOLDING\_REGISTERS**: `3`

Defined in: [src/vars.ts:29](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L29)

FC 3 — Read Holding Registers.

***

### READ\_INPUT\_REGISTERS

> **READ\_INPUT\_REGISTERS**: `4`

Defined in: [src/vars.ts:31](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L31)

FC 4 — Read Input Registers.

***

### READ\_WRITE\_MULTIPLE\_REGISTERS

> **READ\_WRITE\_MULTIPLE\_REGISTERS**: `23`

Defined in: [src/vars.ts:47](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L47)

FC 23 — Read/Write Multiple Registers.

***

### REPORT\_SERVER\_ID

> **REPORT\_SERVER\_ID**: `17`

Defined in: [src/vars.ts:43](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L43)

FC 17 — Report Server ID.

***

### WRITE\_MULTIPLE\_COILS

> **WRITE\_MULTIPLE\_COILS**: `15`

Defined in: [src/vars.ts:39](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L39)

FC 15 — Write Multiple Coils.

***

### WRITE\_MULTIPLE\_REGISTERS

> **WRITE\_MULTIPLE\_REGISTERS**: `16`

Defined in: [src/vars.ts:41](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L41)

FC 16 — Write Multiple Registers.

***

### WRITE\_SINGLE\_COIL

> **WRITE\_SINGLE\_COIL**: `5`

Defined in: [src/vars.ts:33](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L33)

FC 5 — Write Single Coil.

***

### WRITE\_SINGLE\_REGISTER

> **WRITE\_SINGLE\_REGISTER**: `6`

Defined in: [src/vars.ts:35](https://github.com/xiejay97/njs-modbus/blob/fb223a714373b4ae5a1c41b39b7a83c40bf4f9f3/src/vars.ts#L35)

FC 6 — Write Single Register.
