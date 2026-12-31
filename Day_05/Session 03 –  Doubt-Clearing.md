# Session 03 – FPGA Doubt-Clearing and LUT Implementation

## Overview

Today's doubt-clearing session mainly focused on the FPGA homework given during the previous session.

The task involved implementing a Boolean expression using 2-input Look-Up Tables (LUTs).

I had some confusion about how a Boolean expression containing multiple inputs could be implemented using LUTs with a limited number of inputs.

This session helped me understand how a larger Boolean function can be divided into smaller functions and implemented using multiple LUTs.

## Topics Covered

- Revision of FPGA architecture
- Working of Look-Up Tables
- Two-input LUT implementation
- Boolean expression decomposition
- LUT configuration values
- Interconnection between multiple LUTs
- Combinational logic implementation

## Revision – Look-Up Table

A Look-Up Table is a programmable logic resource inside an FPGA that can implement Boolean functions.

It stores the output values corresponding to different input combinations.

The input signals act as selection signals that determine which stored output value is selected.

## Understanding a 2-Input LUT

A 2-input LUT contains:

- Two input signals
- Four possible input combinations
- Four truth-table configuration bits
- One output for the Boolean function

Number of input combinations = 2² = 4

| Input A | Input B | Address |
|---------|---------|---------|
| 0 | 0 | 00 |
| 0 | 1 | 01 |
| 1 | 0 | 10 |
| 1 | 1 | 11 |

By changing the four stored values, different logic functions can be implemented.

## Implementing Different Logic Gates

| A | B | AND | OR | XOR | NAND |
|---|---|-----|----|-----|------|
| 0 | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 |

The same physical LUT resource can be configured to implement any of these functions.

## Homework – Boolean Expression Implementation

### Given Expression

F = (A · B) | (C · D)

Where:

- A, B, C and D are input signals.
- The dot represents the AND operation.
- The vertical bar represents the OR operation.

### Objective

Implement the given Boolean expression using only 2-input LUTs.

## Step 1 – Breaking Down the Expression

A single 2-input LUT cannot directly implement an arbitrary Boolean function that depends on four independent inputs.

Therefore, the expression can be divided into smaller Boolean functions.

X = A AND B

Y = C AND D

F = X OR Y

The complete expression can be implemented using three 2-input LUTs.

| LUT | Inputs | Operation | Output |
|-----|--------|-----------|--------|
| LUT 1 | A, B | AND | X |
| LUT 2 | C, D | AND | Y |
| LUT 3 | X, Y | OR | F |

## Step 2 – Implementation of LUT 1

### Function

X = A AND B

| A | B | Address | Stored Value X |
|---|---|---------|----------------|
| 0 | 0 | 00 | 0 |
| 0 | 1 | 01 | 0 |
| 1 | 0 | 10 | 0 |
| 1 | 1 | 11 | 1 |

Configuration values in ascending address order:

0, 0, 0, 1

## Step 3 – Implementation of LUT 2

### Function

Y = C AND D

| C | D | Address | Stored Value Y |
|---|---|---------|----------------|
| 0 | 0 | 00 | 0 |
| 0 | 1 | 01 | 0 |
| 1 | 0 | 10 | 0 |
| 1 | 1 | 11 | 1 |

Configuration values in ascending address order:

0, 0, 0, 1

## Step 4 – Implementation of LUT 3

### Function

F = X OR Y

| X | Y | Address | Stored Value F |
|---|---|---------|----------------|
| 0 | 0 | 00 | 0 |
| 0 | 1 | 01 | 1 |
| 1 | 0 | 10 | 1 |
| 1 | 1 | 11 | 1 |

Configuration values in ascending address order:

0, 1, 1, 1

## Step 5 – Complete Truth Table

Since the expression contains four independent binary inputs, there are 16 possible input combinations.

| A | B | C | D | X | Y | F |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 |

## Working Example

Consider the following inputs:

- A = 1
- B = 1
- C = 0
- D = 1

### LUT 1

X = 1 AND 1

X = 1

### LUT 2

Y = 0 AND 1

Y = 0

### LUT 3

F = 1 OR 0

F = 1

Therefore, the final output is Logic 1.

## Resource Utilisation

| Resource | Requirement |
|----------|-------------|
| Input signals | 4 |
| Output signals | 1 |
| Intermediate signals | 2 |
| 2-input LUTs | 3 |
| Logic levels | 2 |
| LUT truth-table configuration bits | 12 |
| Flip-Flops | 0 |

Since this is a purely combinational expression, flip-flops are not required for the basic implementation.

## Parallel Operation of LUTs

One of the interesting observations was that LUT 1 and LUT 2 can operate simultaneously because they depend on separate input signals.

LUT 3 depends on the outputs of both LUT 1 and LUT 2.

Therefore, although three LUTs are used, the circuit contains only two levels of logic.

This helped me understand parallel execution in FPGA hardware.

## Relationship Between LUT Size and Resource Usage

The same Boolean expression can be implemented using different LUT architectures.

| LUT Architecture | LUTs Required | Logic Levels |
|------------------|---------------|--------------|
| 2-input LUT | 3 | 2 |
| 3-input LUT | 2 | 2 |
| 4-input LUT | 1 | 1 |
| 6-input LUT | 1 | 1 |

The actual resource mapping depends on the FPGA architecture and implementation tools.

## Understanding Propagation Delay

When multiple LUTs are connected, the overall path delay depends on the LUT delays and routing delays.

For example, assume:

- Each LUT delay = 2 ns
- Routing delay between logic levels = 1 ns

A path passing through two LUT levels would have an approximate delay of:

2 ns + 1 ns + 2 ns = 5 ns

These are assumed values used to understand the concept.

This helped me connect LUT implementation with the delay concepts discussed during the previous day's session.

## Doubts Clarified

- How can a 2-input LUT implement different logic gates?
- How are truth-table values stored inside a LUT?
- How can a four-input Boolean expression be implemented using 2-input LUTs?
- Why are multiple LUTs required?
- How are the outputs of LUTs interconnected?
- Can multiple LUTs operate simultaneously?
- Why are flip-flops unnecessary for this combinational expression?

## My Learning Experience

Initially, I was trying to understand how all four inputs could be directly connected to a 2-input LUT.

After discussing the homework, I understood that the Boolean expression can be divided into smaller functions according to the available hardware resources.

I also learnt that the number of LUTs and the number of logic levels are different.

This exercise helped me understand how a synthesis tool can break down a complex Boolean expression and map it onto the available FPGA architecture.

## Key Takeaways

- A 2-input LUT contains four truth-table configuration bits.
- A LUT can implement different logic functions through configuration.
- Complex expressions can be divided into smaller Boolean functions.
- Independent LUTs can operate simultaneously.
- Routing establishes connections between LUTs.
- Logic depth influences propagation delay.
- Combinational functions do not necessarily require storage elements.