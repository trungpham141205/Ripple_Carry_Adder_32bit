<div align="center">
  <h1>32-bit Ripple-Carry Adder with UART</h1>
  <p><strong>Parameterized arithmetic RTL connected to a serial FPGA demonstration interface</strong></p>
  <p>
    <img src="https://img.shields.io/badge/HDL-Verilog-2563EB?style=flat-square" alt="Verilog" />
    <img src="https://img.shields.io/badge/Interface-UART-F97316?style=flat-square" alt="UART interface" />
    <img src="https://img.shields.io/badge/RTL%20Verification-1000%20Random%20Vectors-22C55E?style=flat-square" alt="1000 random RTL vectors" />
    <img src="https://img.shields.io/badge/UART%20RX-Reverification%20Needed-EAB308?style=flat-square" alt="UART RX reverification needed" />
  </p>
</div>

---

## Overview

A parameterized ripple-carry adder plus a UART wrapper for running 32-bit additions on a Tang Nano 20K-class FPGA flow. The pure adder is combinational; the top-level protocol receives two little-endian operands and returns the sum and carry over UART.

## Project snapshot

| Item | Status |
|---|---|
| Parameterized ripple-carry RTL | Implemented |
| Random self-checking RTL testbench | Implemented (1,000 vectors) |
| UART RX/TX and FPGA wrapper | Implemented |
| Host-side serial regression | Implemented |
| Gowin project/bitstream artifacts | Included |

## Core adder specification

| Property | Value |
|---|---|
| Module | `rippleCarryAdder32bit` |
| Parameter | `SIZE=32` |
| Function | `{cout, sum} = a + b + cin` |
| Architecture | One full adder per bit, carry chained LSB to MSB |
| Latency | Combinational |

```text
cin -> FA[0] -> carry[0] -> ... -> FA[SIZE-1] -> cout
```

The combinational critical path grows approximately with `SIZE`, so this architecture is intended for clarity and FPGA demonstration rather than maximum-frequency arithmetic.

## UART top-level

`top.v` connects the adder to `uart_rx` and `uart_tx`.

### Interface

| Port | Direction | Description |
|---|---|---|
| `clk` | Input | FPGA clock |
| `rst_n` | Input | Active-low reset for wrapper state |
| `uart_rx` | Input | UART receive line |
| `uart_tx` | Output | UART transmit line |

### Parameters

| Parameter | Default | Notes |
|---|---:|---|
| `CLKS_PER_BIT` | 234 | Approximately 115200 baud with a 27 MHz clock |
| `SIZE` | 32 | Keep at 32 for the current fixed-width UART wrapper |

### Packet format

Input is exactly eight bytes, little-endian:

| Byte index | Field |
|---:|---|
| 0..3 | `a[31:0]`, least-significant byte first |
| 4..7 | `b[31:0]`, least-significant byte first |

`cin` is tied to zero in the FPGA wrapper. The response is five bytes:

| Byte index | Field |
|---:|---|
| 0..3 | `sum[31:0]`, least-significant byte first |
| 4 | `{7'b0, cout}` |

The result is latched after the eighth received byte and transmitted one byte at a time.

## Repository structure

```text
.
├── src/
│   ├── fullAdder.v
│   ├── rippleCarryAdder32bit.v
│   ├── uart_rx.v
│   ├── uart_tx.v
│   ├── top.v
│   └── transmitter.py
├── sim/
│   ├── tbRippleCarryAdder32bit.v
│   └── run.tcl
└── tang20k/fpga_project/
    └── src/                 # FPGA source copy and constraints
```

## RTL verification

The self-checking testbench generates 1,000 random `(a, b, cin)` vectors and compares the 33-bit DUT result with `a + b + cin`.

```bash
vsim -do sim/run.tcl
```

Expected result: zero failed comparisons.

The committed testbench verifies the adder core only. It does not exercise UART framing, reset, back-to-back packets or malformed serial traffic.

## FPGA/host test

Install the host dependency:

```bash
python3 -m pip install pyserial
```

Example after programming the FPGA:

```bash
python3 src/transmitter.py \
  --port /dev/ttyUSB0 \
  --baud 115200 \
  --directed 0xFFFFFFFF:0x1 0x12345678:0x11111111 \
  --num 1000 \
  --seed 42 \
  --out results.csv
```

The script sends directed and unique random operand pairs, checks the returned sum/carry and records latency plus PASS/FAIL in CSV.

## Known limitations

- `SIZE` is parameterized in the core but the UART wrapper storage/protocol is fixed at 32 bits.
- The UART wrapper does not transport `cin`; it always adds with `cin=0`.
- UART RX/TX modules rely on declaration-time initialization and do not expose explicit reset ports.
- In the current `uart_rx` next-state logic, the start-bit state moves to data reception before waiting for the configured half-bit sample point. Treat hardware UART reception as needing re-verification/fix before claiming a robust 115200-baud interface.
- There is no packet header, checksum, timeout recovery or busy response.
- Generated implementation files are committed; source and constraints should remain the authoritative design inputs.
