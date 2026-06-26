# Benchmark Report

- Generated: 2026-06-24T18:16:52.043Z
- Duration: 16790s
- Runs per test: 5

## Environment

| Signal | Value |
|--------|-------|
| Platform | linux x64 |
| CPU | AMD Ryzen 7 9800X3D 8-Core Processor |
| Cores | 16 |
| Memory | 23 GB |
| Node.js | v24.16.0 |
| V8 | 13.6.233.17-node.49 |

## Competitors

| Library | Version |
|---------|---------|
| njs-modbus | 4.0.0 |
| jsmodbus | 4.0.10 |
| modbus-serial | 8.0.25 |

## Methodology

- Latency percentiles are computed from a reservoir sample of per-operation timings.
- Multi-run results use the median run to reduce environment jitter.
- Jitter-contaminated measurements are flagged when the event-loop stall detector fires.
- Memory deltas are reported after forced GC; the noise-floor baseline is subtracted to produce `netHeapGrowthKB`.
- Chaos overall correct rate uses recoverable frames as the denominator: `sum(framesCorrect) / sum(expectedCorrect)` across scenes with `expectedCorrect > 0`. Fully-unrecoverable scenes (e.g. `corrupt`, `truncated`) are excluded from the rate so a perfect parser shows 100%.
- `njs-modbus` uses `queueStrategy: 'fifo'` in sequential modes to match the FIFO request ordering of `jsmodbus` and `modbus-serial`; multi-connection TCP tests use `queueStrategy: 'concurrent'` for true pipelining.

## Encode / Decode Micro-benchmark

Pure CPU micro-benchmark of njs-modbus encode/decode hot paths — no network I/O. Each op completes in sub-microsecond time, so `Ops/sec` and `CPU (µs/op)` are the reliable indicators; per-op latency at this scale is dominated by `process.hrtime` overhead and is omitted.

| Suite | Ops/sec | CPU (µs/op) |
|-------|---------|-------------|
| tcpReqEncode | 9.59 M | 0.11 |
| tcpResEncode | 8.08 M | 0.13 |
| tcpReqDecode | 9.04 M | 0.11 |
| tcpResDecode | 8.90 M | 0.11 |
| rtuReqEncode | 9.19 M | 0.11 |
| rtuResEncode | 1.93 M | 0.52 |
| rtuReqDecode | 6.72 M | 0.15 |
| rtuResDecode | 1.88 M | 0.53 |
| asciiReqEncode | 9.15 M | 0.11 |
| asciiResEncode | 2.47 M | 0.41 |
| asciiReqDecode | 7.31 M | 0.14 |
| asciiResDecode | 1.79 M | 0.57 |

## Transport Suite

End-to-end FC03 (read 50 holding registers) over real transports. TCP runs over loopback (`127.0.0.1`); RTU and ASCII run over a `socat` PTY pair paced to a 115200-baud line, so serial throughput is bounded by the byte-time RTT, not by the library.

`vs Baseline` compares each library's Ops/sec to njs-modbus in the same row group; 🏆 marks the highest Ops/sec within a group regardless of library.

### Sequential (depth=1)

One master, one connection, awaits each response before issuing the next request. Reflects single-request round-trip cost; P99 surfaces tail jitter that Avg would mask.

| Transport | Library | Ops/sec | vs Baseline | P50 (µs) | P99 (µs) | CPU (µs/op) |
|-----------|---------|---------|-------------|----------|----------|-------------|
| **TCP** | **njs-modbus** 🏆 | **99.83 k** | **1.00x** | 8.5 | 40.4 | 10.87 |
|  | jsmodbus | 63.88 k | 0.64x | 13.3 | 59.5 | 16.3 |
|  | modbus-serial | 871 | <0.01x | 1,142.6 | 1,243.5 | 84.81 |
| **RTU** | **njs-modbus** 🏆 | **104** | **1.00x** | 560.8 | 923.7 | 801.49 |
|  | jsmodbus | 104 | 1.00x | 577.9 | 1,010 | 698.69 |
|  | modbus-serial | 31 | 0.30x | 31,918.8 | 32,254.9 | 796.17 |
| **ASCII** | **njs-modbus** 🏆 | **51** | **1.00x** | 602.4 | 984 | 837.95 |

### Multi-connection (connections=8)

8 independent TCP connections, each issuing depth-1 requests in parallel. Serial transports are skipped — RTU/ASCII share a single physical line and cannot host independent masters.

| Transport | Library | Ops/sec | vs Baseline | P50 (µs) | P99 (µs) | CPU (µs/op) |
|-----------|---------|---------|-------------|----------|----------|-------------|
| **TCP** | **njs-modbus** 🏆 | **115.26 k** | **1.00x** | 59.4 | 159.1 | 75.03 |
|  | jsmodbus | 67.45 k | 0.59x | 99.7 | 265.1 | 123.95 |
|  | modbus-serial | 6.40 k | 0.06x | 1,234.1 | 1,429.1 | 196.89 |

## All Function Codes

Per-function-code TCP throughput. Each (FC, library) cell runs in its own worker against a fresh server on a dedicated port, so workers never share an event loop. FC08/17/22/23/43 are njs-modbus-only (jsmodbus has no client implementation); modbus-serial omits FC08/17/22/23.

`vs Baseline` compares each library's Ops/sec to njs-modbus in the same FC group; 🏆 marks the highest Ops/sec within a group regardless of library.

### All Function Codes — Normal payload

Read 100 coils / 50 registers, write 100 coils / 50 registers, mask write a single register, issue FC08/0 return-query-data diagnostic. Per-FC TCP throughput; loopback only.

| Function Code | Library | Ops/sec | vs Baseline | P50 (µs) | P99 (µs) | CPU (µs/op) | GC (ns/op) |
|---------------|---------|---------|-------------|----------|----------|-------------|------------|
| **01 Read Coils** | **njs-modbus** 🏆 | **105.41 k** | **1.00x** | 8 | 39 | 40.69 | 100 |
|  | jsmodbus | 677 | <0.01x | 975 | 7,404 | 4,643.11 | 139,360 |
|  | modbus-serial | 869 | <0.01x | 1,142 | 1,240 | 1,420.85 | 590 |
| **02 Read Discrete Inputs** | **njs-modbus** 🏆 | **108.55 k** | **1.00x** | 8 | 37 | 30.89 | 93 |
|  | jsmodbus | 680 | <0.01x | 975 | 7,442 | 4,639.02 | 141,167 |
|  | modbus-serial | 869 | <0.01x | 1,145 | 1,236 | 350.18 | 517 |
| **03 Read Holding Registers** | **njs-modbus** 🏆 | **107.42 k** | **1.00x** | 8 | 37 | 41.09 | 98 |
|  | jsmodbus | 63.67 k | 0.59x | 13 | 62 | 50.35 | 113 |
|  | modbus-serial | 872 | <0.01x | 1,141 | 1,232 | 336.11 | 426 |
| **04 Read Input Registers** | **njs-modbus** 🏆 | **107.97 k** | **1.00x** | 8 | 35 | 40.86 | 97 |
|  | jsmodbus | 63.55 k | 0.59x | 13 | 62 | 66.64 | 112 |
|  | modbus-serial | 870 | <0.01x | 1,140 | 1,245 | 1,518.45 | 438 |
| **05 Write Single Coil** | **njs-modbus** 🏆 | **110.28 k** | **1.00x** | 8 | 35 | 39.13 | 88 |
|  | jsmodbus | 68.89 k | 0.62x | 12 | 54 | 60.22 | 94 |
|  | modbus-serial | 876 | <0.01x | 1,135 | 1,216 | 1,418.68 | 336 |
| **06 Write Single Register** | **njs-modbus** 🏆 | **110.91 k** | **1.00x** | 8 | 37 | 30.15 | 89 |
|  | jsmodbus | 68.29 k | 0.62x | 12 | 56 | 60.84 | 94 |
|  | modbus-serial | 875 | <0.01x | 1,137 | 1,220 | 319.94 | 343 |
| **08/0 Diagnostics Return Query Data** | **njs-modbus** 🏆 | **107.79 k** | **1.00x** | 8 | 38 | 39.71 | 96 |
| **15 Write Multiple Coils** | **njs-modbus** 🏆 | **106.42 k** | **1.00x** | 8 | 37 | 31.38 | 96 |
|  | jsmodbus | 418 | <0.01x | 1,758 | 8,115 | 8,102.05 | 177,657 |
|  | modbus-serial | 874 | <0.01x | 1,139 | 1,223 | 326.98 | 552 |
| **16 Write Multiple Registers** | **njs-modbus** 🏆 | **104.22 k** | **1.00x** | 8 | 38 | 42.21 | 100 |
|  | jsmodbus | 61.05 k | 0.59x | 14 | 64 | 53.21 | 112 |
|  | modbus-serial | 872 | <0.01x | 1,141 | 1,227 | 331.42 | 403 |
| **17 Report Server ID** | **njs-modbus** 🏆 | **109.34 k** | **1.00x** | 8 | 36 | 40.03 | 94 |
| **22 Mask Write Register** | **njs-modbus** 🏆 | **109.36 k** | **1.00x** | 8 | 35 | 39.93 | 92 |
| **23 Read/Write Multiple Registers** | **njs-modbus** 🏆 | **103.93 k** | **1.00x** | 8 | 38 | 42.64 | 105 |
| **43 Read Device Identification** | **njs-modbus** 🏆 | **93.17 k** | **1.00x** | 9 | 43 | 23.85 | 107 |
|  | modbus-serial | 868 | <0.01x | 1,146 | 1,237 | 357.39 | 385 |

### All Function Codes — Max payload

Read 2000 coils / 125 registers, write 1968 coils / 125 registers; FC08/0 uses its standard 2-byte query payload. Stresses encode/decode against the protocol upper bound.

| Function Code | Library | Ops/sec | vs Baseline | P50 (µs) | P99 (µs) | CPU (µs/op) | GC (ns/op) |
|---------------|---------|---------|-------------|----------|----------|-------------|------------|
| **01 Read Coils** | **njs-modbus** 🏆 | **85.82 k** | **1.00x** | 10 | 43 | 49.99 | 176 |
|  | jsmodbus | 669 | <0.01x | 1,007 | 7,378 | 4,765.97 | 138,600 |
|  | modbus-serial | 830 | <0.01x | 1,185 | 1,429 | 1,723.88 | 9,379 |
| **02 Read Discrete Inputs** | **njs-modbus** 🏆 | **87.58 k** | **1.00x** | 10 | 41 | 48.85 | 171 |
|  | jsmodbus | 661 | <0.01x | 1,007 | 7,523 | 4,786.21 | 143,379 |
|  | modbus-serial | 830 | <0.01x | 1,187 | 1,415 | 679.9 | 9,210 |
| **03 Read Holding Registers** | **njs-modbus** 🏆 | **103.23 k** | **1.00x** | 8 | 39 | 44.08 | 118 |
|  | jsmodbus | 61.63 k | 0.60x | 14 | 64 | 52.06 | 117 |
|  | modbus-serial | 868 | <0.01x | 1,145 | 1,255 | 358.93 | 550 |
| **04 Read Input Registers** | **njs-modbus** 🏆 | **103.52 k** | **1.00x** | 8 | 40 | 44.01 | 120 |
|  | jsmodbus | 60.80 k | 0.59x | 14 | 65 | 70.29 | 122 |
|  | modbus-serial | 865 | <0.01x | 1,146 | 1,269 | 1,583.07 | 600 |
| **05 Write Single Coil** | **njs-modbus** 🏆 | **110.01 k** | **1.00x** | 8 | 37 | 39.22 | 90 |
|  | jsmodbus | 67.55 k | 0.61x | 12 | 56 | 61.46 | 95 |
|  | modbus-serial | 876 | <0.01x | 1,135 | 1,223 | 1,419.01 | 364 |
| **06 Write Single Register** | **njs-modbus** 🏆 | **110.42 k** | **1.00x** | 8 | 36 | 30.31 | 90 |
|  | jsmodbus | 67.88 k | 0.61x | 12 | 55 | 61.13 | 95 |
|  | modbus-serial | 875 | <0.01x | 1,137 | 1,218 | 316.04 | 351 |
| **08/0 Diagnostics Return Query Data** | **njs-modbus** 🏆 | **108.30 k** | **1.00x** | 8 | 38 | 39.64 | 96 |
| **15 Write Multiple Coils** | **njs-modbus** 🏆 | **74.72 k** | **1.00x** | 12 | 45 | 44.59 | 198 |
|  | jsmodbus | 396 | <0.01x | 1,878 | 8,248 | 8,616.69 | 181,034 |
|  | modbus-serial | 842 | 0.01x | 1,176 | 1,384 | 505.79 | 2,902 |
| **16 Write Multiple Registers** | **njs-modbus** 🏆 | **96.41 k** | **1.00x** | 9 | 42 | 45.64 | 120 |
|  | jsmodbus | 58.35 k | 0.61x | 14 | 67 | 55.74 | 121 |
|  | modbus-serial | 870 | <0.01x | 1,144 | 1,235 | 345.85 | 475 |
| **17 Report Server ID** | **njs-modbus** 🏆 | **109.76 k** | **1.00x** | 8 | 37 | 40.09 | 89 |
| **22 Mask Write Register** | **njs-modbus** 🏆 | **109.58 k** | **1.00x** | 8 | 37 | 39.81 | 90 |
| **23 Read/Write Multiple Registers** | **njs-modbus** 🏆 | **89.89 k** | **1.00x** | 9 | 45 | 53.51 | 205 |
| **43 Read Device Identification** | **njs-modbus** 🏆 | **93.09 k** | **1.00x** | 9 | 43 | 36.32 | 107 |
|  | modbus-serial | 869 | <0.01x | 1,145 | 1,236 | 352.88 | 385 |

### Normal vs Max payload

Pairs each (FC, library) cell across the Normal and Max payload runs and reports the relative change. `↑` = the metric moved in the better direction (Ops/sec up, or CPU/GC/P99 down); `↓` = worse. Larger payloads cost encode/decode time, so dropping ops/sec and rising P99 are expected.

| Function Code | Library | Ops/sec | CPU (µs/op) | GC (ns/op) | P99 (µs) |
|---------------|---------|---------|-------------|------------|----------|
| **01 Read Coils** | **njs-modbus** | 105.41 k → 85.82 k (↓18.6%) | 40.69 → 49.99 (↓22.9%) | 100 → 176 (↓76.0%) | 39 → 43 (↓10.3%) |
|  | jsmodbus | 677 → 669 (↓1.2%) | 4,643.11 → 4,765.97 (↓2.6%) | 139,360 → 138,600 (↑0.5%) | 7,404 → 7,378 (↑0.4%) |
|  | modbus-serial | 869 → 830 (↓4.5%) | 1,420.85 → 1,723.88 (↓21.3%) | 590 → 9,379 (↓1489.7%) | 1,240 → 1,429 (↓15.2%) |
| **02 Read Discrete Inputs** | **njs-modbus** | 108.55 k → 87.58 k (↓19.3%) | 30.89 → 48.85 (↓58.1%) | 93 → 171 (↓83.9%) | 37 → 41 (↓10.8%) |
|  | jsmodbus | 680 → 661 (↓2.8%) | 4,639.02 → 4,786.21 (↓3.2%) | 141,167 → 143,379 (↓1.6%) | 7,442 → 7,523 (↓1.1%) |
|  | modbus-serial | 869 → 830 (↓4.5%) | 350.18 → 679.9 (↓94.2%) | 517 → 9,210 (↓1681.4%) | 1,236 → 1,415 (↓14.5%) |
| **03 Read Holding Registers** | **njs-modbus** | 107.42 k → 103.23 k (↓3.9%) | 41.09 → 44.08 (↓7.3%) | 98 → 118 (↓20.4%) | 37 → 39 (↓5.4%) |
|  | jsmodbus | 63.67 k → 61.63 k (↓3.2%) | 50.35 → 52.06 (↓3.4%) | 113 → 117 (↓3.5%) | 62 → 64 (↓3.2%) |
|  | modbus-serial | 872 → 868 (↓0.5%) | 336.11 → 358.93 (↓6.8%) | 426 → 550 (↓29.1%) | 1,232 → 1,255 (↓1.9%) |
| **04 Read Input Registers** | **njs-modbus** | 107.97 k → 103.52 k (↓4.1%) | 40.86 → 44.01 (↓7.7%) | 97 → 120 (↓23.7%) | 35 → 40 (↓14.3%) |
|  | jsmodbus | 63.55 k → 60.80 k (↓4.3%) | 66.64 → 70.29 (↓5.5%) | 112 → 122 (↓8.9%) | 62 → 65 (↓4.8%) |
|  | modbus-serial | 870 → 865 (↓0.6%) | 1,518.45 → 1,583.07 (↓4.3%) | 438 → 600 (↓37.0%) | 1,245 → 1,269 (↓1.9%) |
| **05 Write Single Coil** | **njs-modbus** | 110.28 k → 110.01 k (↓0.2%) | 39.13 → 39.22 (↓0.2%) | 88 → 90 (↓2.3%) | 35 → 37 (↓5.7%) |
|  | jsmodbus | 68.89 k → 67.55 k (↓1.9%) | 60.22 → 61.46 (↓2.1%) | 94 → 95 (↓1.1%) | 54 → 56 (↓3.7%) |
|  | modbus-serial | 876 → 876 (↑0.0%) | 1,418.68 → 1,419.01 (↓0.0%) | 336 → 364 (↓8.3%) | 1,216 → 1,223 (↓0.6%) |
| **06 Write Single Register** | **njs-modbus** | 110.91 k → 110.42 k (↓0.4%) | 30.15 → 30.31 (↓0.5%) | 89 → 90 (↓1.1%) | 37 → 36 (↑2.7%) |
|  | jsmodbus | 68.29 k → 67.88 k (↓0.6%) | 60.84 → 61.13 (↓0.5%) | 94 → 95 (↓1.1%) | 56 → 55 (↑1.8%) |
|  | modbus-serial | 875 → 875 (↑0.0%) | 319.94 → 316.04 (↑1.2%) | 343 → 351 (↓2.3%) | 1,220 → 1,218 (↑0.2%) |
| **08/0 Diagnostics Return Query Data** | **njs-modbus** | 107.79 k → 108.30 k (↑0.5%) | 39.71 → 39.64 (↑0.2%) | 96 → 96 (↑0.0%) | 38 → 38 (↑0.0%) |
| **15 Write Multiple Coils** | **njs-modbus** | 106.42 k → 74.72 k (↓29.8%) | 31.38 → 44.59 (↓42.1%) | 96 → 198 (↓106.3%) | 37 → 45 (↓21.6%) |
|  | jsmodbus | 418 → 396 (↓5.3%) | 8,102.05 → 8,616.69 (↓6.4%) | 177,657 → 181,034 (↓1.9%) | 8,115 → 8,248 (↓1.6%) |
|  | modbus-serial | 874 → 842 (↓3.7%) | 326.98 → 505.79 (↓54.7%) | 552 → 2,902 (↓425.7%) | 1,223 → 1,384 (↓13.2%) |
| **16 Write Multiple Registers** | **njs-modbus** | 104.22 k → 96.41 k (↓7.5%) | 42.21 → 45.64 (↓8.1%) | 100 → 120 (↓20.0%) | 38 → 42 (↓10.5%) |
|  | jsmodbus | 61.05 k → 58.35 k (↓4.4%) | 53.21 → 55.74 (↓4.8%) | 112 → 121 (↓8.0%) | 64 → 67 (↓4.7%) |
|  | modbus-serial | 872 → 870 (↓0.2%) | 331.42 → 345.85 (↓4.4%) | 403 → 475 (↓17.9%) | 1,227 → 1,235 (↓0.7%) |
| **17 Report Server ID** | **njs-modbus** | 109.34 k → 109.76 k (↑0.4%) | 40.03 → 40.09 (↓0.2%) | 94 → 89 (↑5.3%) | 36 → 37 (↓2.8%) |
| **22 Mask Write Register** | **njs-modbus** | 109.36 k → 109.58 k (↑0.2%) | 39.93 → 39.81 (↑0.3%) | 92 → 90 (↑2.2%) | 35 → 37 (↓5.7%) |
| **23 Read/Write Multiple Registers** | **njs-modbus** | 103.93 k → 89.89 k (↓13.5%) | 42.64 → 53.51 (↓25.5%) | 105 → 205 (↓95.2%) | 38 → 45 (↓18.4%) |
| **43 Read Device Identification** | **njs-modbus** | 93.17 k → 93.09 k (↓0.1%) | 23.85 → 36.32 (↓52.3%) | 107 → 107 (↑0.0%) | 43 → 43 (↑0.0%) |
|  | modbus-serial | 868 → 869 (↑0.1%) | 357.39 → 352.88 (↑1.3%) | 385 → 385 (↑0.0%) | 1,237 → 1,236 (↑0.1%) |

## Chaos Scenes

End-to-end resilience benchmark: sends corrupted, fragmented, and sticky frames to real Modbus servers and measures frame-level correctness, recovery latency after noise stops, and any heap retained across the run.

- **Sent (plan/actual)**: planned request count vs requests actually completed. When the circuit breaker trips (5 consecutive timeouts), remaining requests are marked failed instantly and the actual count drops below plan. Shown as a single value when plan equals actual.
- **Correct / Failed / Extra**: absolute frame counts. **Failed** = sent frames that did not receive a correct response. **Extra** = received frames that do not match any sent request.
- **✅ / ❌**: scene pass/fail mark before the library name. RTU and ASCII pass when the library recovers every recoverable frame from the byte stream (`framesCorrect == expectedCorrect`). TCP also passes under a stricter per-packet rule: parse from the start of each `socket.write` packet until the first error, count only frames whose header lands at a packet boundary or immediately follows another counted frame (`framesCorrect == expectedStrictCorrect`).
- **Recovery P99**: P99 latency (µs) of 100 clean frames sent after chaos noise stops; measures how quickly a parser re-syncs. A trailing ⚠ means the event-loop stall detector fired during the run and latency may be inflated.
- **Max CPU (µs)**: worst-case single-iteration CPU time. <1000 µs (1 ms) is flat-line stable; higher values indicate occasional CPU stalls that could jitter application-layer timing.
- **Net heap (KB)**: heapUsed delta after forced GC + settle, with a calibrated noise floor subtracted. Lower is better; a positive value means the library retained memory across the window.

### TCP

- ✅ **njs-modbus**: passed 12/12 scenes, overall correct rate 92.0%
- jsmodbus: passed 9/12 scenes, overall correct rate 100.0%
- modbus-serial: passed 9/12 scenes, overall correct rate 100.0%

| Scene | Library | Sent | Correct | Failed | Extra | Recovery P99 (µs) | Max CPU (µs) | Net heap (KB) |
|-------|---------|------|---------|--------|-------|-------------------|--------------|---------------|
| **drip-1** | **✅ njs-modbus** | 2,000 | 2,000 | 0 | 0 | 514.1 | 4,945 | 463.13 |
|  | ✅ jsmodbus | 2,000 | 2,000 | 0 | 0 | 181.7 | 4,606 | 456.32 |
|  | ✅ modbus-serial | 2,000 | 2,000 | 0 | 0 | 1,272.2 | 4,768 | 489.12 |
| **drip-10** | **✅ njs-modbus** | 2,000 | 20,000 | 0 | 0 | 178.3 | 6,724 | 363.62 |
|  | ✅ jsmodbus | 2,000 | 20,000 | 0 | 0 | 176 | 12,195 | 363.6 |
|  | ✅ modbus-serial | 2,000 | 20,000 | 0 | 0 | 1,263.5 | 13,619 | 394.59 |
| **sticky-2** | **✅ njs-modbus** | 2,000 | 4,000 | 0 | 0 | 178.4 | 5,135 | 450.23 |
|  | ✅ jsmodbus | 2,000 | 4,000 | 0 | 0 | 185.1 | 10,946 | 392.6 |
|  | ✅ modbus-serial | 2,000 | 4,000 | 0 | 0 | 1,434.1 | 12,330 | 478.2 |
| **sticky-10** | **✅ njs-modbus** | 2,000 | 20,000 | 0 | 0 | 150.8 | 5,117 | 413.33 |
|  | ✅ jsmodbus | 2,000 | 20,000 | 0 | 0 | 252.2 | 11,423 | 403.13 |
|  | ✅ modbus-serial | 2,000 | 20,000 | 0 | 0 | 1,397.9 | 13,095 | 444 |
| **sticky-50** | **✅ njs-modbus** | 2,000 | 100,000 | 0 | 0 | 166.5 | 8,129 | 276.85 |
|  | ✅ jsmodbus | 2,000 | 100,000 | 0 | 0 | 167.6 | 11,573 | 287.02 |
|  | ✅ modbus-serial | 2,000 | 100,000 | 0 | 0 | 1,321.8 | 11,750 | 295.44 |
| **garbage-2B** | **✅ njs-modbus** | 2,000 | 2,000 | 2,000 | 0 | 330.9 | 10,489 | 407.45 |
|  | ❌ jsmodbus | 2,000 / 5 | 0 | 3,998 | 0 | - | 1,662 | 10.55 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 1,754 | 10.91 |
| **mixed** | **✅ njs-modbus** | 2,000 | 2,000 | 4,000 | 0 | 158 | 11,562 | 422.13 |
|  | ❌ jsmodbus | 2,000 / 5 | 0 | 5,997 | 0 | - | 2,121 | 20.06 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 5,997 | 0 | - | 2,400 | 22.35 |
| **corrupt-len** | **✅ njs-modbus** | 2,000 / 5 | 0 | 3,998 | 0 | - | 1,734 | 2.39 |
|  | ✅ jsmodbus | 2,000 | 2,000 | 2,000 | 0 | 208.8 | 11,448 | 410.59 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 1,935 | 11.7 |
| **garbage-256B** | **✅ njs-modbus** | 2,000 / 5 | 0 | 1,999 | 0 | - | 1,917 | 23.91 |
|  | ✅ jsmodbus | 2,000 / 5 | 0 | 1,999 | 0 | - | 1,946 | 12.38 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 1,999 | 0 | - | 1,735 | 16.51 |
| **chunk-2B** | **✅ njs-modbus** | 2,000 | 10,000 | 0 | 0 | 332.4 | 5,655 | 378.51 |
|  | ✅ jsmodbus | 2,000 | 10,000 | 0 | 0 | 188.2 | 13,590 | 386.94 |
|  | ✅ modbus-serial | 2,000 | 10,000 | 0 | 0 | 1,365.5 | 12,194 | 444.13 |
| **garbage-after** | **✅ njs-modbus** | 2,000 | 2,000 | 8,000 | 0 | 206.5 | 13,174 | 412.37 |
|  | ❌ jsmodbus | 2,000 / 5 | 0 | 9,995 | 0 | - | 2,020 | 6.88 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 9,995 | 0 | - | 1,709 | 10.77 |
| **truncated** | **✅ njs-modbus** | 2,000 / 5 | 0 | 3,998 | 0 | - | 1,934 | 15.63 |
|  | ✅ jsmodbus | 2,000 / 5 | 0 | 3,998 | 0 | - | 1,911 | 16.64 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 1,796 | 16.55 |

### RTU

- **njs-modbus**: passed 10/12 scenes, overall correct rate 93.8%
- jsmodbus: passed 8/12 scenes, overall correct rate 99.3%
- modbus-serial: passed 3/12 scenes, overall correct rate 45.9%

| Scene | Library | Sent | Correct | Failed | Extra | Recovery P99 (µs) | Max CPU (µs) | Net heap (KB) |
|-------|---------|------|---------|--------|-------|-------------------|--------------|---------------|
| **drip-1** | **✅ njs-modbus** | 2,000 | 2,000 | 0 | 0 | 994.9 | 9,618 | 563.81 |
|  | ✅ jsmodbus | 2,000 | 2,000 | 0 | 0 | 930.1 | 9,870 | 582.87 |
|  | ✅ modbus-serial | 2,000 | 2,000 | 0 | 0 | 32,718.7 | 10,149 | 619.65 |
| **drip-10** | **✅ njs-modbus** | 2,000 | 20,000 | 0 | 0 | 848 | 27,210 | 422.72 |
|  | ✅ jsmodbus | 2,000 | 20,000 | 0 | 0 | 883 | 29,439 | 366.93 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 19,990 | 0 | - | 12,947 | 9.87 |
| **sticky-2** | **✅ njs-modbus** | 2,000 | 4,000 | 0 | 0 | 907.1 | 5,066 | 517.72 |
|  | ✅ jsmodbus | 2,000 | 4,000 | 0 | 0 | 898.5 | 5,095 | 526.47 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,491 | 25 |
| **sticky-10** | **✅ njs-modbus** | 2,000 | 20,000 | 0 | 0 | 899.4 | 10,849 | 505.2 |
|  | ✅ jsmodbus | 2,000 | 20,000 | 0 | 0 | 904.3 | 9,396 | 520.4 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 19,990 | 0 | - | 2,442 | 25.38 |
| **sticky-50** | **✅ njs-modbus** | 2,000 | 100,000 | 0 | 0 | 935.8 | 25,145 | 349.83 |
|  | ✅ jsmodbus | 2,000 | 100,000 | 0 | 0 | 970.4 | 10,843 | 405.77 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 99,950 | 0 | - | 3,064 | 25.99 |
| **garbage-2B** | **❌ njs-modbus** | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,119 | 16.97 |
|  | ❌ jsmodbus | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,201 | 24.24 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,506 | 26.23 |
| **mixed** | **❌ njs-modbus** | 2,000 | 3,386 | 2,841 | 227 | 959.8 | 13,481 | 542.9 |
|  | ❌ jsmodbus | 2,000 / 5 | 0 | 5,997 | 0 | - | 3,788 | 25.02 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 5,997 | 0 | - | 4,274 | 25.28 |
| **corrupt-crc** | **✅ njs-modbus** | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,536 | 11.11 |
|  | ✅ jsmodbus | 2,000 | 2,000 | 2,000 | 0 | 882.3 | 12,082 | 480.31 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,729 | 26.32 |
| **garbage-256B** | **✅ njs-modbus** | 2,000 / 5 | 0 | 1,999 | 0 | - | 1,992 | 11.15 |
|  | ✅ jsmodbus | 2,000 / 5 | 0 | 1,999 | 0 | - | 2,422 | 24.8 |
|  | ❌ modbus-serial | 2,000 | 0 | 4,000 | 2,000 | 32,724.5 | 6,223 | 581.98 |
| **chunk-2B** | **✅ njs-modbus** | 2,000 | 10,000 | 0 | 0 | 908.7 | 13,777 | 545.2 |
|  | ✅ jsmodbus | 2,000 | 10,000 | 0 | 0 | 887.2 | 12,925 | 515.45 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 9,995 | 0 | - | 4,974 | 11.43 |
| **garbage-after** | **✅ njs-modbus** | 2,000 | 2,000 | 8,000 | 0 | 923.1 | 12,235 | 476.14 |
|  | ❌ jsmodbus | 2,000 / 5 | 0 | 9,995 | 0 | - | 2,298 | 11.26 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 9,995 | 0 | - | 2,412 | 25.38 |
| **truncated** | **✅ njs-modbus** | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,366 | 11.15 |
|  | ❌ jsmodbus | 2,000 | 1,000 | 3,000 | 0 | - | 13,609 | 536.31 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,474 | 25 |

### ASCII

- ✅ **njs-modbus**: passed 14/14 scenes, overall correct rate 100.0%
- modbus-serial: passed 5/14 scenes, overall correct rate 0.0%

| Scene | Library | Sent | Correct | Failed | Extra | Recovery P99 (µs) | Max CPU (µs) | Net heap (KB) |
|-------|---------|------|---------|--------|-------|-------------------|--------------|---------------|
| **drip-1** | **✅ njs-modbus** | 2,000 | 2,000 | 0 | 0 | 977.5 | 11,450 | 556.08 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 1,999 | 0 | - | 5,544 | 20.04 |
| **drip-10** | **✅ njs-modbus** | 2,000 | 20,000 | 0 | 0 | 1,295.2 | 39,631 | 395.84 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 19,990 | 0 | - | 26,057 | 18.32 |
| **sticky-2** | **✅ njs-modbus** | 2,000 | 4,000 | 0 | 0 | 869.5 | 6,984 | 545.03 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,091 | 18.56 |
| **sticky-10** | **✅ njs-modbus** | 2,000 | 20,000 | 0 | 0 | 946 | 10,770 | 496.76 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 19,990 | 0 | - | 2,422 | 17.15 |
| **sticky-50** | **✅ njs-modbus** | 2,000 | 100,000 | 0 | 0 | 913.8 | 24,486 | 328.85 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 99,950 | 0 | - | 2,310 | 23.28 |
| **garbage-2B** | **✅ njs-modbus** | 2,000 | 4,000 | 0 | 0 | 852.3 | 6,714 | 541.07 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,185 | 19.88 |
| **mixed** | **✅ njs-modbus** | 2,000 | 6,000 | 0 | 0 | 988.1 | 9,401 | 501.38 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 5,997 | 0 | - | 5,034 | 19.18 |
| **corrupt-lrc** | **✅ njs-modbus** | 2,000 | 2,000 | 2,000 | 0 | 956 | 12,604 | 472.59 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,101 | 19.88 |
| **garbage-256B** | **✅ njs-modbus** | 2,000 | 2,000 | 0 | 0 | 953.4 | 7,176 | 527.81 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 1,999 | 0 | - | 2,301 | 18.34 |
| **chunk-2B** | **✅ njs-modbus** | 2,000 | 10,000 | 0 | 0 | 913.7 | 17,745 | 395.91 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 9,995 | 0 | - | 9,263 | 14.23 |
| **garbage-after** | **✅ njs-modbus** | 2,000 | 10,000 | 0 | 0 | 1,015.1 | 7,859 | 521.36 |
|  | ❌ modbus-serial | 2,000 / 5 | 0 | 9,995 | 0 | - | 2,015 | 18.34 |
| **truncated** | **✅ njs-modbus** | 2,000 | 2,000 | 2,000 | 0 | 885.2 | 12,690 | 452.61 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,483 | 18.43 |
| **colon-inject** | **✅ njs-modbus** | 2,000 | 2,000 | 2,000 | 0 | 1,027.8 | 11,757 | 481.24 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,391 | 19.88 |
| **cr-no-lf** | **✅ njs-modbus** | 2,000 | 2,000 | 2,000 | 0 | 1,025.7 | 12,249 | 463.12 |
|  | ✅ modbus-serial | 2,000 / 5 | 0 | 3,998 | 0 | - | 2,152 | 19.88 |

### Scene key

- `drip-1` — Single frame drip-fed one byte at a time
- `drip-10` — 10 frames drip-fed one byte at a time
- `sticky-2` — 2 valid frames stuck together
- `sticky-10` — 10 valid frames stuck together
- `sticky-50` — 50 frames with varying register counts stuck together
- `garbage-2B` — Valid frame + 2 bytes garbage + valid frame
- `mixed` — 3 frames with interleaved garbage, sent in 3-byte chunks
- `corrupt-len` — MBAP length field corrupted in first frame
- `garbage-256B` — 256 bytes garbage followed by one valid frame
- `chunk-2B` — 5 frames sent in 2-byte chunks (crosses frame boundaries)
- `garbage-after` — 5 frames with 4 bytes garbage after each
- `truncated` — Truncated first frame followed by valid second frame
- `corrupt-crc` — Last byte (checksum) corrupted in first frame
- `corrupt-lrc` — Last byte (checksum) corrupted in first frame
- `colon-inject` — Colon injected mid-first-frame (forces parser restart)
- `cr-no-lf` — First frame has CR+CR instead of CR+LF

## Measurement Confidence & Diagnostics

### Sample integrity

- **Encode/Decode micro-benchmark**: 12 tests, 380.3 M samples collected; 12/12 overflowed reservoir (cap 100,000); 0.04% outliers removed (IQR 1.5×).
- **Transport suite**: 10 tests, 22.6 M samples collected; 5/10 overflowed reservoir (cap 100,000); 0.35% outliers removed (IQR 1.5×).
- **All Function Codes (Normal)**: 30 tests, 206.4 M samples collected; 27/30 overflowed reservoir (cap 100,000); 0.19% outliers removed (IQR 1.5×).
- **All Function Codes (Max)**: 30 tests, 193.0 M samples collected; 25/30 overflowed reservoir (cap 100,000); 0.21% outliers removed (IQR 1.5×).
- **Chaos scenes**: 100 tests, 986.6 k samples collected; 0/100 overflowed reservoir (cap 100,000); 6.60% outliers removed (IQR 1.5×).

### Chaos resilience runtime

- **Circuit breaker tripped**: 46/100 (scene, library) cells — TCP/jsmodbus: garbage-2B, mixed, garbage-256B, garbage-after, truncated; TCP/modbus-serial: garbage-2B, mixed, corrupt-len, garbage-256B, garbage-after, truncated; TCP/njs-modbus: corrupt-len, garbage-256B, truncated; RTU/modbus-serial: drip-10, sticky-2, sticky-10, sticky-50, garbage-2B, mixed, corrupt-crc, chunk-2B, garbage-after, truncated; RTU/jsmodbus: garbage-2B, mixed, garbage-256B, garbage-after; RTU/njs-modbus: garbage-2B, corrupt-crc, garbage-256B, truncated; ASCII/modbus-serial: drip-1, drip-10, sticky-2, sticky-10, sticky-50, garbage-2B, mixed, corrupt-lrc, garbage-256B, chunk-2B, garbage-after, truncated, colon-inject, cr-no-lf.
- **Jitter contamination flagged**: 0/100 cells — none.
