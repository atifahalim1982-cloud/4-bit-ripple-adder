# 4-bit-ripple-adder
 4-bit Ripple Carry Adder using four Full Adder circuits connected in series. It adds two 4-bit binary numbers and produces a 4-bit sum along with a final carry output.  
# 4-Bit Ripple Carry Adder

## Project Overview
This project implements a 4-bit Ripple Carry Adder using four Full Adder circuits designed in CircuitVerse.

The circuit adds two 4-bit binary numbers and generates a 4-bit sum along with a final carry output.

## Objective
- Understand binary addition.
- Learn the working of Half Adders and Full Adders.
- Understand carry generation and propagation.
- Design combinational logic circuits.
- Learn how multiple Full Adders can be connected to perform multi-bit addition.

## Components Used
Each Full Adder is constructed using:
- 2 XOR gates
- 2 AND gates
- 1 OR gate

The complete 4-bit circuit uses:
- 4 Full Adder stages
- 8 input switches (A0–A3 and B0–B3)
- Initial carry input (C0 = 0)
- 4 sum outputs (S0–S3)
- 1 final carry output (C4)

## Working Principle
A Ripple Carry Adder consists of multiple Full Adders connected in series.

Each Full Adder receives two input bits and a carry input. It produces a sum bit and a carry output.

The carry output from one Full Adder becomes the carry input of the next stage.

The addition begins with the least significant bit (LSB) and proceeds towards the most significant bit (MSB).

## Full Adder Logic Equations

**Sum:**

Sum = A XOR B XOR Cin

**Carry Output:**

Cout = (A AND B) OR ((A XOR B) AND Cin)

## Example

| Input A | Input B | Result |
|---|---|---|
| 0101 (5) | 0011 (3) | 1000 (8) |

## Software Used
- CircuitVerse – Digital logic circuit design and simulation
- GitHub – Project documentation and version control

## Project File
`4-bit Ripple Carry Adder.cv`

## Learning Outcomes
- Understanding combinational logic.
- Designing and connecting Full Adder circuits.
- Understanding carry propagation.
- Performing multi-bit binary addition.
- Applying Boolean algebra in practical circuit design.

## Future Improvements
- Verify all input combinations through simulation.
- Implement the design using Verilog HDL.
- Create a Verilog testbench.
- Analyse propagation delay and circuit performance.
- Perform RTL synthesis using Yosys.

---
**Project Status:** CircuitVerse design and simulation in progress.
