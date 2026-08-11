# 4-Bit Arithmetic Logic Unit (ALU) using Verilog

## Project Overview
This project implements a **4-Bit Arithmetic Logic Unit (ALU)** in Verilog HDL. The ALU performs basic arithmetic and logical operations based on a 3-bit select input. It is one of the fundamental building blocks of processors and digital systems.

## Features
- 4-bit ALU implementation
- Arithmetic operations (Addition, Subtraction)
- Logical operations (AND, OR, XOR, NOT)
- Shift Left and Shift Right operations
- Verilog HDL implementation
- Testbench for functional verification
- Simulation waveform included

## Supported Operations

| Select (sel) | Operation |
|--------------|-----------|
| 000 | Addition (A + B) |
| 001 | Subtraction (A - B) |
| 010 | AND |
| 011 | OR |
| 100 | XOR |
| 101 | NOT A |
| 110 | Left Shift A |
| 111 | Right Shift A |

## Project Structure

| File | Description |
|------|-------------|
| alu_4bit.v | 4-bit ALU Design |
| alu_4bit_tb.v | Testbench |
| expected_output.txt | Expected Output |
| simulation.png | Simulation Waveform |
| README.md | Documentation |

## Software Used
- Xilinx Vivado
- ModelSim
- Icarus Verilog
- GTKWave

## Author
Your Name