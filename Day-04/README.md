# Day 04 – Half Subtractor using Verilog HDL

## Objective
Design and simulate a Half Subtractor using Verilog HDL.

## Concepts Learned
- Binary subtraction
- Half Subtractor architecture
- Difference and Borrow outputs
- XOR gate
- NOT gate
- AND gate
- Boolean expressions
- Testbench creation and simulation

## Boolean Expressions

Difference = A XOR B

Borrow = NOT A AND B

## Truth Table

| A | B | Difference | Borrow |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

## Tools Used
- EDA Playground
- Icarus Verilog

## Files
- `half_subtractor.v` – Half Subtractor design.
- `tb_half_subtractor.v` – Half Subtractor testbench.

## Learning Outcome
Successfully designed and simulated a Half Subtractor using XOR, NOT and AND operations.

**Challenge:** 50 Days of Verilog  
**Progress:** Day 4/50
