# Session 01 – Transistors, Digital Circuits and VLSI Domains

## Overview

Today's CEO session focused on understanding how digital circuits work at the transistor level. We explored how transistors behave as switches, how binary information is represented physically and how different VLSI domains contribute to chip development.

We also discussed the skills required in different areas of VLSI and the difference between functional bugs and physical defects.

## Topics Covered

- Working of transistors in digital circuits
- Transistors as electronic switches
- Understanding VDD and GND
- Transistors and interconnecting wires
- Threshold voltage
- Binary representation of information
- Finite representation of values
- Summation of powers of 2
- Different domains in VLSI
- Skills required for VLSI engineers
- Functional bugs and physical defects

## Understanding Digital Circuits at the Fundamental Level

In the previous sessions, we discussed how the digital part of a chip performs processing and storage operations.

Today's session helped me understand how these operations are physically implemented inside a chip.

At a fundamental level, digital CMOS logic is built using:

- Transistors
- Interconnecting wires

Transistors perform switching operations, while wires establish electrical connections between different components.

By connecting transistors in different arrangements, we can construct logic gates, storage elements and complex digital circuits.

## Transistor as a Switch

A transistor is a semiconductor device that can control the flow of electrical current.

In digital circuits, transistors are commonly operated as electronic switches.

A mechanical switch is controlled manually, whereas a transistor can be controlled electrically.

| Mechanical Switch | Transistor |
|-------------------|------------|
| Controlled manually | Controlled electrically |
| Physical movement | Electronic switching |
| Relatively slow operation | High-speed operation |
| Used in everyday electrical devices | Used in electronic circuits |

## Understanding VDD and GND

While studying circuit diagrams, I learnt about two important reference points.

| Term | Description |
|------|-------------|
| VDD | Positive power supply in typical CMOS circuits |
| GND | Ground or reference potential |

In a simplified digital circuit:

- A voltage close to VDD represents Logic 1.
- A voltage close to GND represents Logic 0.

The switching arrangement determines whether the output is connected towards VDD or GND.

## MOSFET Terminals

MOSFET stands for Metal Oxide Semiconductor Field Effect Transistor.

The important terminals of a MOSFET are:

| Terminal | Function |
|----------|----------|
| Gate | Controls channel formation |
| Source | Supplies charge carriers |
| Drain | Receives charge carriers |
| Body | Influences electrical characteristics |

## Types of MOSFETs Used in CMOS

### NMOS Transistor

An NMOS transistor is commonly used in the pull-down network of a CMOS circuit.

When a sufficient positive gate-to-source voltage is applied, the transistor conducts.

In a simplified CMOS switching model:

- Logic 0 at the gate → OFF
- Logic 1 at the gate → ON

### PMOS Transistor

A PMOS transistor is commonly used in the pull-up network of a CMOS circuit.

It conducts when its gate voltage is sufficiently lower than its source voltage.

In a simplified CMOS switching model:

- Logic 0 at the gate → ON
- Logic 1 at the gate → OFF

| Input | NMOS | PMOS |
|-------|------|------|
| 0 | OFF | ON |
| 1 | ON | OFF |

## Understanding Threshold Voltage

Threshold voltage is an important electrical characteristic of a MOSFET.

It approximately represents the gate-to-source voltage at which a conducting channel forms under specified conditions.

For an enhancement-mode NMOS transistor:

- When VGS is below VTH, the transistor conducts very little current.
- When VGS exceeds VTH, a conducting channel develops.

Where:

- VGS represents gate-to-source voltage.
- VTH represents threshold voltage.

### My Understanding

A transistor does not directly understand the numbers 0 and 1.

It responds to physical electrical conditions.

Digital circuits interpret particular voltage ranges as binary logic levels.

This helped me understand how physical electrical behaviour is used to implement digital information.

## Example – CMOS Inverter

A CMOS inverter consists of:

- One PMOS transistor
- One NMOS transistor
- VDD
- GND
- One input
- One output

The PMOS transistor connects the output towards VDD, while the NMOS transistor connects the output towards GND.

### Case 1 – Input is Logic 0

- PMOS turns ON.
- NMOS turns OFF.
- The output is pulled towards VDD.
- Output becomes Logic 1.

### Case 2 – Input is Logic 1

- PMOS turns OFF.
- NMOS turns ON.
- The output is pulled towards GND.
- Output becomes Logic 0.

### Truth Table

| Input | PMOS | NMOS | Output |
|-------|------|------|--------|
| 0 | ON | OFF | 1 |
| 1 | OFF | ON | 0 |

This arrangement implements the functionality of a NOT gate.

I found this example particularly helpful because it connected the transistor-level circuit with the Boolean logic that I had previously studied.

## Binary Representation

Digital systems commonly represent information using two logic states.

- Logic 0
- Logic 1

A single binary digit is called a bit.

Multiple bits can be combined to represent different numerical values, instructions, characters and other information.

## Why Is Digital Representation Finite?

A physical digital system contains a finite number of storage elements and hardware resources.

Therefore, the number of distinct values that can be represented using a fixed number of bits is limited.

| Number of Bits | Possible Combinations | Unsigned Range |
|----------------|-----------------------|----------------|
| 1 | 2 | 0 to 1 |
| 2 | 4 | 0 to 3 |
| 3 | 8 | 0 to 7 |
| 4 | 16 | 0 to 15 |
| 8 | 256 | 0 to 255 |
| 16 | 65,536 | 0 to 65,535 |

For N bits:

Number of possible combinations = 2^N

Maximum unsigned value = 2^N - 1

## Summation of Powers of 2

Every position in a binary number has a weight represented by a power of 2.

Consider the binary number 1101.

| Binary Digit | Position | Weight | Contribution |
|--------------|----------|--------|--------------|
| 1 | 3 | 2³ | 8 |
| 1 | 2 | 2² | 4 |
| 0 | 1 | 2¹ | 0 |
| 1 | 0 | 2⁰ | 1 |

Decimal Value = 8 + 4 + 0 + 1

Decimal Value = 13

### General Formula

$$
N = \sum_{i=0}^{n-1} b_i 2^i
$$

Where:

- N is the decimal value.
- bᵢ is the binary digit at position i.
- i represents the bit position.
- n represents the total number of bits.

### Binary Fraction Example

Consider the binary number 0.101.

Decimal Value = 1 × 2⁻¹ + 0 × 2⁻² + 1 × 2⁻³

Decimal Value = 0.5 + 0 + 0.125

Decimal Value = 0.625

This helped me understand how digital systems represent both integer and fractional values using powers of 2.

## Different Domains in VLSI

Another important part of today's session was understanding the different career domains within the VLSI industry.

A chip goes through multiple stages before reaching the final customer.

Each stage requires engineers with different technical skills and responsibilities.

## 1. RTL Design

RTL stands for Register Transfer Level.

RTL Design Engineers translate design specifications into hardware descriptions using languages such as Verilog and SystemVerilog.

### Responsibilities

- Understanding design specifications
- Developing digital architecture
- Writing synthesizable RTL
- Designing combinational and sequential circuits
- Implementing finite state machines
- Optimising hardware functionality

### Skills Required

- Digital electronics
- Verilog and SystemVerilog
- Computer architecture
- FSM design
- Timing fundamentals
- Logical thinking
- Synthesis concepts

## 2. Design Verification (DV)

Design Verification ensures that the implemented hardware design behaves according to its specification.

A Design Verification Engineer aims to identify functional bugs before the chip is manufactured.

### Responsibilities

- Understanding design specifications
- Developing verification plans
- Creating testbenches
- Generating test scenarios
- Checking expected and actual outputs
- Debugging functional failures
- Analysing coverage

### Skills Required

- Digital electronics
- Verilog
- SystemVerilog
- UVM
- Assertions
- Functional coverage
- Waveform analysis
- Debugging
- Logical and analytical thinking
- Communication skills

### Example

Consider a multiplexer that should select input A when the selection signal is 0.

If the design selects input B instead, the verification engineer must identify and report the incorrect behaviour.

## 3. Design for Testability (DFT)

DFT stands for Design for Testability.

DFT involves adding test structures to a design so that manufacturing defects can be detected efficiently after fabrication.

### Responsibilities

- Scan chain insertion
- Automatic Test Pattern Generation (ATPG)
- Built-In Self-Test (BIST)
- Fault coverage analysis
- Memory testing
- Improving controllability and observability

### Skills Required

- Digital electronics
- Sequential circuits
- Fault models
- Scan architecture
- ATPG concepts
- Scripting
- Test pattern analysis

## 4. Physical Design (PD)

Physical Design converts a synthesized netlist into a physical layout that can be manufactured.

### Responsibilities

- Floorplanning
- Power planning
- Placement
- Clock Tree Synthesis
- Routing
- Static Timing Analysis
- Physical verification
- Layout optimisation

### Skills Required

- Semiconductor fundamentals
- CMOS concepts
- Timing analysis
- Physical design flow
- Power and area optimisation
- Tcl scripting
- Analytical thinking

## Comparison of VLSI Domains

| Domain | Primary Responsibility |
|--------|------------------------|
| RTL Design | Implementing hardware functionality |
| Design Verification | Identifying functional design bugs |
| DFT | Enabling detection of manufacturing defects |
| Physical Design | Creating a manufacturable physical layout |

## Difference Between a Bug and a Defect

One of the important concepts I learnt was the distinction between a functional bug and a physical manufacturing defect.

### Functional Bug

A functional bug occurs when the design fails to behave according to the intended specification.

Examples:

- Incorrect logic implementation
- Wrong output for an input combination
- Incorrect state transition
- Improper reset behaviour
- Protocol violation

### Physical Manufacturing Defect

A physical defect may occur during semiconductor manufacturing.

Examples:

- Broken interconnection
- Unintended short circuit
- Defective transistor
- Material contamination
- Manufacturing-related structural damage

| Functional Bug | Physical Manufacturing Defect |
|----------------|-------------------------------|
| Error in intended design behaviour | Physical imperfection in manufactured hardware |
| Can originate during design | Can originate during fabrication |
| Investigated through design verification | Detected through manufacturing tests |
| Example – Incorrect adder logic | Example – Broken wire |

Physical Design Engineers also check layout and timing issues before manufacturing, while DFT and production testing help detect defects in fabricated chips.

## My Interest in Design Verification

Among the different VLSI domains, I am particularly interested in Design Verification.

I understood that a verification engineer must think about different possibilities, identify unexpected scenarios and question whether the design works correctly under all specified conditions.

I want to develop the following skills throughout this bootcamp:

- Logical reasoning
- Analytical thinking
- Waveform interpretation
- Test scenario generation
- Debugging
- Technical communication
- Understanding specifications
- Asking meaningful questions

## My Learning Experience

Today's session helped me understand the connection between the physical behaviour of transistors and the digital functionality of a chip.

It was interesting to see how binary information is physically represented through electrical signals and how complex circuits can be constructed using transistors and wires.

The discussion about different VLSI domains also gave me a clearer understanding of the skills I need to develop to pursue a career in Design Verification.