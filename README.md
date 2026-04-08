# Parameterized-ALU-verilog

Overview:

This project implements a parameterized Arithmetic Logic Unit (ALU) in Verilog HDL. The design supports configurable bit-width and multiple arithmetic, logical, and shift operations.

 Features:

- Parameterized design (supports N-bit operations)
- Arithmetic Operations:
  - Addition (ADD)
  - Subtraction (SUB)
  - Increment (INC)
  - Decrement (DEC)
- Logical Operations:
  - AND, OR, XOR, NOT
- Shift Operations:
  - Logical Left Shift (SLL)
  - Logical Right Shift (SRL)
  - Arithmetic Right Shift (SRA)

Flags Implemented:

- Zero Flag
- Carry Flag
- Negative Flag
- Overflow Flag

 Verification:

A comprehensive testbench was developed to verify:
- Arithmetic correctness
- Flag behavior
- Edge cases (overflow, zero, negative)
- Functionality across multiple widths (4-bit and 8-bit)

Tools Used:

- Verilog HDL
- Vivado Simulator 

 Simulation Output
<img width="1090" height="601" alt="image" src="https://github.com/user-attachments/assets/839cb74d-1639-474f-90af-4226fcfa8506" />


Key Learning:

- Parameterized RTL design
- Flag computation logic
- Testbench development and verification
- Debugging and simulation analysis

Future Improvements:

- Extend to 16-bit / 32-bit
- Add more operations (multiplication, division)
- Pipeline the ALU
