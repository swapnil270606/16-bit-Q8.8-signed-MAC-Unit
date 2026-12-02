# 16-Bit Signed Q8.8 Multiply-Accumulate (MAC) Unit

## 1. Project Overview

This project implements a **16-bit signed Q8.8 Multiply-Accumulate (MAC) Unit** using Verilog HDL, with FPGA implementation targeting the Nexys A7 platform.

A MAC unit performs multiplication followed by accumulation. It is widely used in Digital Signal Processing (DSP), image processing, and hardware acceleration applications.

The design supports signed fixed-point arithmetic and incorporates operand registers, pipelined multiplication, accumulation, output scaling, saturation, and overflow detection.

## 2. Q8.8 Fixed-Point Representation

The design uses a 16-bit signed Q8.8 fixed-point format.

- **8 integer-side bits:** Represent the integer portion, including the sign bit.
- **8 fractional bits:** Represent the fractional portion.

Each 16-bit input represents a signed numerical value with a scaling factor of 2⁸ (256).

For example:

| Decimal Value | Q8.8 Representation |
|---|---|
| 1.0 | 0x0100 |
| 2.5 | 0x0280 |
| -1.0 | 0xFF00 |
| 0.5 | 0x0080 |

This representation allows decimal values to be processed efficiently using integer-based hardware arithmetic.

## 3. Mathematical Operation

The MAC unit performs the following operation:

**Product:**

P = A × B

**Accumulation:**

ACC = ACC + P

**Output Scaling:**

Output = ACC >>> 8

The accumulated result is shifted right by 8 bits to restore the Q8.8 scaling before generating the 16-bit output.

The design uses a 40-bit accumulator to provide additional precision and guard bits during accumulation.

## 4. Key Features

- 16-bit signed Q8.8 fixed-point inputs.
- 16 × 16-bit signed multiplication.
- Pipelined product generation.
- 40-bit accumulation register.
- Arithmetic right-shift for fixed-point scaling.
- Parameterized rounding logic (disabled in the current configuration).
- Output saturation to prevent overflow.
- Positive and negative overflow detection.
- Synchronous reset and accumulator clear.
- Push-button debouncing and switch synchronization.
- Multiplexed 7-segment display interface.

## 5. Design Architecture

The design consists of four main Verilog modules:

### A. mac_core

The main computational module responsible for MAC operations.

Its functions include:
- Loading and storing signed input operands.
- Performing multiplication.
- Registering the multiplication result.
- Accumulating products in a 40-bit register.
- Scaling the accumulated result.
- Performing saturation and overflow detection.

### B. mac_board_top

The top-level module that connects the MAC core to the FPGA development board.

It handles:
- Clock and reset inputs.
- Push-button control signals.
- Switch inputs for operand loading.
- LED output.
- Seven-segment display interface.

### C. btn_cond

A button-conditioning module that implements synchronization and debouncing to generate clean control pulses from mechanical push buttons.

### D. seg7_mux

A seven-segment display controller that multiplexes the stored operands across the eight-digit display.

## 6. Hardware Controls

The board-level design uses switches and push buttons for interaction.

| FPGA Input | Function |
|---|---|
| SW[15:0] | Operand input |
| BTNL | Load operand A |
| BTNR | Load operand B |
| BTNC | Enable accumulation |
| BTNU | Clear accumulator |
| CPU_RESETN | Reset |
| CLK100MHZ | 100 MHz clock |

The computed 16-bit MAC output is displayed on the LEDs, while the stored operands are displayed using the seven-segment display.

## 7. Verification and Simulation

A self-checking Verilog testbench (`mac_tb.v`) was developed to verify both the MAC core and the board-level interface.

The verification includes:

- Integer multiplication.
- Integer and fractional multiplication.
- Signed multiplication.
- Multiple accumulation operations.
- Accumulator clearing.
- Positive and negative overflow conditions.
- Output saturation.
- 200 randomized accumulation steps.
- Switch and push-button based board-level operation.

The testbench compares actual outputs against expected results and reports PASS or FAIL for individual checks.

The simulation also generates a waveform file (`wave.vcd`) for signal-level analysis.

## 8. FPGA Implementation

**Target Platform:** Nexys A7-100T  
**FPGA Family:** Xilinx Artix-7  
**HDL:** Verilog  
**Design and Synthesis Tool:** Xilinx Vivado

The XDC constraints file defines:
- FPGA pin assignments.
- I/O standards.
- 100 MHz system clock.
- Input and output timing constraints.
- LED and seven-segment display connections.

## 9. Synthesis Results

The reported synthesis and implementation results are:

| Resource / Parameter | Result |
|---|---:|
| LUTs | 100 |
| Flip-Flops | 233 |
| DSP48E1 | 1 |
| Setup Slack | +3.122 ns |
| Estimated Power | 0.158 W |

These results demonstrate the resource utilization and timing performance of the synthesized design.

## 10. Project Structure

```text
16-bit-Q8.8-signed-MAC-Unit/
│
├── mac_design.v
│   ├── mac_board_top
│   ├── mac_core
│   ├── btn_cond
│   └── seg7_mux
│
├── mac_tb.v
│   └── Self-checking testbench
│
├── constraints.xdc
│   └── FPGA pin and timing constraints
│
└── README.md
    └── Project documentation
```

## 11. Running the Simulation

The design can be simulated using Icarus Verilog.

Compile the design and testbench:

```bash
iverilog -g2012 -o sim mac_tb.v mac_design.v
```

Run the simulation:

```bash
vvp sim
```

The testbench displays verification results in the console and generates `wave.vcd` for waveform analysis.

## 12. Learning Outcomes

Through this project, I gained practical experience in:

- RTL design using Verilog HDL.
- Signed fixed-point arithmetic.
- Pipelined digital system design.
- Multiply-Accumulate architecture.
- Overflow handling and saturation logic.
- Self-checking testbench development.
- FPGA synthesis and timing constraints.
- Hardware resource utilization analysis.

---

**Tools & Technologies:** Verilog HDL | Xilinx Vivado | Artix-7 FPGA | Icarus Verilog | Digital Design | Fixed-Point Arithmetic

