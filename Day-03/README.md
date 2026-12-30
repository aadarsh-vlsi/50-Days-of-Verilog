# Day 03 – Full Adder using Verilog HDL

## Objective
Design and simulate a Full Adder using Verilog HDL.

## Concepts Learned
- Full Adder architecture
- Three-input binary addition
- Carry input (Cin)
- Sum and Carry output
- XOR, AND and OR operations
- Boolean expressions
- Testbench development
- Simulation and output verification

## Boolean Expressions

Sum = A XOR B XOR Cin

Cout = (A AND B) OR (B AND Cin) OR (A AND Cin)

## Truth Table

| A | B | Cin | Sum | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

## Tools Used
- EDA Playground
- Icarus Verilog

## Files
- `full_adder.v` – Full Adder design
- `tb_full_adder.v` – Full Adder testbench

## Learning Outcome
Successfully designed and simulated a Full Adder that adds three single-bit binary inputs and generates Sum and Carry outputs.

**Challenge:** 50 Days of Verilog  
**Progress:** Day 3/50
