# Session 3 – Introduction to FPGA

**Date:** 28 December 2026

## Overview

This session gave me a high-level understanding of FPGA, its basic architecture, internal building blocks and how a hardware design is implemented on an FPGA.

## Topics Covered

- Introduction to FPGA
- Basic FPGA architecture
- Configurable Logic Blocks (CLBs)
- Look-Up Tables (LUTs)
- Flip-Flops (FFs)
- Interconnect blocks
- Switch matrices
- Synthesis process
- Netlist generation
- Bitstream generation
- FPGA configuration

## My Understanding

### What is an FPGA?

FPGA stands for Field Programmable Gate Array. It is a semiconductor device that can be configured and reconfigured after manufacturing to perform different digital hardware functions.

### Basic Architecture of FPGA

An FPGA consists of several programmable building blocks that work together to implement a digital circuit.

#### Configurable Logic Blocks (CLBs)

CLBs are the basic logic building blocks of an FPGA. They contain resources such as LUTs and Flip-Flops to perform logic operations and store information.

#### Look-Up Tables (LUTs)

LUTs are used to implement combinational logic functions. They store predefined output values for different combinations of inputs.

#### Flip-Flops (FFs)

Flip-Flops are used to store binary information. A single Flip-Flop can store one bit of data and is commonly used in sequential circuits.

#### Interconnect Blocks

Interconnects provide programmable routing paths between different building blocks inside an FPGA.

#### Switch Matrix

A switch matrix helps establish connections between different routing paths based on the required hardware design.

## FPGA Design Flow

### Synthesis

Synthesis converts a hardware description written in an HDL, such as Verilog, into a hardware representation using logic elements.

### Netlist Generation

A netlist represents the components of a digital circuit and the connections between them.

### Placement and Routing

The logic elements are assigned to available resources inside the FPGA, and the required connections are established between them.

### Bitstream Generation

A bitstream is a binary configuration file containing the information required to configure the FPGA.

### FPGA Configuration

The generated bitstream is loaded into the FPGA to implement the required hardware functionality.

## Key Takeaways

- LUTs are used for logic processing.
- Flip-Flops are used for data storage.
- Interconnects and switch matrices provide connectivity.
- Synthesis converts an HDL design into a hardware representation.
- A bitstream is used to configure the FPGA.

## What I Found Interesting

The most interesting part of this session was understanding how the same FPGA can be configured to perform different hardware functions without changing the physical chip.

I also learned how processing, storage and connectivity work together inside an FPGA. This made me curious about how a Verilog code is converted into an actual working hardware circuit through the FPGA design flow.