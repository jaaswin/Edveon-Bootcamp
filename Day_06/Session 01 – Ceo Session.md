# Session 01 – Chip Architecture and Computer Architecture

## Overview

Today's CEO session focused on understanding chip architecture, computer architecture and the responsibilities of a Chip Architect.

We discussed how architectural decisions influence the functionality, performance and efficiency of a chip. We also explored how instructions are executed inside a processor and how mathematical operations such as multiplication can be performed using addition and shift operations.

The session encouraged me to think about how hardware is designed according to application requirements.

## Topics Covered

- Introduction to chip architecture
- Roles and responsibilities of a Chip Architect
- Computer architecture
- Instructions inside a processor
- Instruction execution
- Arithmetic operations
- Multiplication using addition and shifting
- Instruction count optimisation
- Introduction to additional self-learning topics

## What Is Chip Architecture?

Chip architecture is the high-level organisation of the functional components inside a chip and the way these components communicate to achieve the required functionality.

Before designing a chip, engineers need to understand the application requirements and decide how the internal hardware should be organised.

Some of the important components of a chip may include:

- Processing units
- Memory units
- Control units
- Registers
- Communication interfaces
- Interconnects
- Specialised hardware accelerators

The arrangement and selection of these components depend on the purpose of the chip.

## Who Is a Chip Architect?

A Chip Architect is responsible for defining the high-level technical structure of a chip based on its functional requirements and performance targets.

The architect makes decisions about what hardware resources are required, how different blocks interact and how the overall system should operate.

### Roles and Responsibilities

- Understanding product requirements
- Defining the overall chip architecture
- Identifying required functional blocks
- Selecting suitable processing architectures
- Planning memory organisation
- Defining communication interfaces
- Analysing performance requirements
- Balancing power, performance and area
- Identifying potential design limitations
- Coordinating with design and verification teams

## Decisions Made by a Chip Architect

### 1. Processing Requirements

The architect determines what type of computation the chip needs to perform.

Depending on the application, the chip may require:

- General-purpose processors
- Graphics Processing Units (GPUs)
- Digital Signal Processors (DSPs)
- AI accelerators
- Dedicated hardware processing blocks

### 2. Memory Requirements

The architect considers:

- How much memory is required?
- What type of memory should be used?
- How frequently will data be accessed?
- How fast should data be transferred?
- Should memory be located inside or outside the chip?

### 3. Communication Requirements

Different blocks inside a chip must communicate with one another.

The architect decides how information should be transferred between processing units, memory and external devices.

### 4. Power, Performance and Area

One important consideration in chip architecture is PPA.

| Parameter | Description |
|-----------|-------------|
| Power | Energy consumption during operation |
| Performance | Speed and amount of work completed |
| Area | Physical silicon area occupied by the design |

Increasing performance may require additional hardware resources, which can increase power consumption and chip area.

The architect must balance these requirements according to the intended application.

## Example – Architecture of a Calculator

To understand the role of a Chip Architect, I considered a simple calculator.

Before designing the calculator, several decisions must be made.

- What arithmetic operations should be supported?
- How many bits should each input contain?
- Should multiplication have dedicated hardware?
- How should intermediate results be stored?
- How should the output be displayed?
- Should operations execute sequentially or concurrently?

Based on these requirements, the calculator may contain:

- Input interface
- Registers
- Adder
- Subtractor
- Multiplier
- Multiplexer
- Control unit
- Output interface

This example helped me understand how a product requirement is converted into a hardware architecture.

## Computer Architecture

Computer architecture describes the organisation and behaviour of a computing system and how hardware components work together to execute instructions.

The major components of a basic computer architecture include:

| Component | Function |
|-----------|----------|
| CPU | Executes instructions |
| ALU | Performs arithmetic and logical operations |
| Control Unit | Coordinates instruction execution |
| Registers | Provide temporary storage |
| Memory | Stores instructions and data |
| Input Unit | Receives external information |
| Output Unit | Provides processed information |
| Interconnect | Transfers information between components |

## What Is an Instruction?

An instruction is an encoded command that tells a processor which operation to perform and which operands or resources to use.

A processor executes instructions according to its Instruction Set Architecture (ISA).

### Types of Instructions

| Instruction | Purpose |
|-------------|---------|
| ADD | Addition |
| SUB | Subtraction |
| MUL | Multiplication |
| AND | Logical AND |
| OR | Logical OR |
| LOAD | Read data from memory |
| STORE | Write data to memory |
| SHIFT | Shift binary digits |
| JUMP | Change instruction execution flow |

### Example

ADD R3, R1, R2

This instruction represents:

R3 = R1 + R2

Where:

- ADD represents the operation.
- R1 and R2 contain the input operands.
- R3 stores the result.

The actual instruction format depends on the processor architecture.

## Instruction Execution Cycle

A processor typically performs several operations while executing an instruction.

### Fetch

The processor retrieves an instruction from instruction memory or cache.

### Decode

The control logic identifies the operation and the required operands.

### Execute

The required processing unit performs the operation.

### Memory Access

Data is read from or written to memory when required.

### Write Back

The result is written into the appropriate destination register when necessary.

This is a simplified representation of instruction execution. Modern processors may overlap these stages using pipelining.

## Multiplication Using Addition

One interesting discussion during the session was how multiplication can be implemented using simpler arithmetic operations.

Consider:

5 × 4 = 20

Using repeated addition:

5 + 5 + 5 + 5 = 20

This approach requires three addition operations when starting with the first value of 5.

For larger multiplication values, repeated addition can require many operations.

This made me think about alternative methods of performing multiplication efficiently.

## Multiplication Using Left Shift

A binary left shift by one position multiplies an unsigned integer by 2, provided sufficient bits are available to represent the result.

### Example

Consider the decimal number 5.

Binary representation = 00000101

Left shift by one position:

00000101 << 1 = 00001010

Decimal value = 10

Left shift by two positions:

00000101 << 2 = 00010100

Decimal value = 20

Therefore:

5 × 4 = 5 << 2

### General Formula

$$
N \times 2^k = N << k
$$

This relationship assumes that the result fits within the available bit width.

## Multiplication Using Shift and Addition

Multiplication by a value that is not a power of 2 can also be performed by decomposing the multiplier into powers of 2.

### Example 1 – Multiplication by 5

5 = 4 + 1

Therefore:

A × 5 = (A × 4) + A

A × 5 = (A << 2) + A

Consider A = 6.

- 6 << 2 = 24
- 24 + 6 = 30

Result = 30

### Example 2 – Multiplication by 10

10 = 8 + 2

Therefore:

A × 10 = (A << 3) + (A << 1)

Consider A = 7.

- 7 << 3 = 56
- 7 << 1 = 14
- 56 + 14 = 70

Result = 70

### Example 3 – Multiplication by 13

13 = 8 + 4 + 1

Therefore:

A × 13 = (A << 3) + (A << 2) + A

Consider A = 5.

- 5 << 3 = 40
- 5 << 2 = 20
- 40 + 20 + 5 = 65

Result = 65

## Instruction Optimisation

Using shift and addition operations can reduce the number of operations compared with repeated addition.

| Operation | Alternative Implementation |
|-----------|----------------------------|
| A × 2 | A << 1 |
| A × 4 | A << 2 |
| A × 8 | A << 3 |
| A × 3 | (A << 1) + A |
| A × 5 | (A << 2) + A |
| A × 9 | (A << 3) + A |
| A × 10 | (A << 3) + (A << 1) |

However, a processor with a dedicated multiplication instruction may perform multiplication more efficiently than multiple shift and addition instructions.

The best implementation depends on:

- Processor architecture
- Available hardware resources
- Instruction latency
- Instruction count
- Power consumption
- Area requirements

## Additional Topics Assigned for Self-Learning

We were encouraged to explore the following topics independently.

### Token

A token can represent a unit of information, permission or work within a system.

The exact meaning depends on the architecture or communication protocol.

### Metrics

Metrics are measurable parameters used to evaluate the performance and efficiency of a system.

Examples include:

- Latency
- Throughput
- Power consumption
- Clock frequency
- Instructions per cycle
- Memory bandwidth

### Hot Code

Hot code refers to portions of a program that are executed frequently.

Identifying frequently executed code can help engineers focus their optimisation efforts on operations that have a greater impact on overall performance.

### PCI

PCI stands for Peripheral Component Interconnect.

It is a communication standard used to connect peripheral devices to a computer system.

PCI Express (PCIe) is a newer high-speed serial interconnect commonly used for devices such as graphics cards and SSDs.

### DDR

DDR stands for Double Data Rate.

DDR memory technology transfers data on both the rising and falling edges of a clock-related timing signal.

It is widely used to provide high-bandwidth memory access in computing systems.

## Questions I Want to Explore Further

- How does a Chip Architect decide the number of processing units?
- How is memory capacity determined during architecture planning?
- Why do different processors execute the same operation at different speeds?
- Does reducing instruction count always improve performance?
- When is a dedicated multiplier preferable to shift-and-add operations?
- How does memory bandwidth affect processor performance?
- How does communication between different hardware blocks take place?

## My Learning Experience

Today's session helped me understand that chip development begins with several important architectural decisions.

I found the multiplication example particularly interesting because it showed how the same mathematical operation can be implemented in different ways depending on the available hardware.

I also understood that improving the performance of a chip requires considering computation, memory, communication and resource utilisation together.