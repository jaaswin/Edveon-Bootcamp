# Session 05 – FPGA Architecture and Building Blocks

## Overview

Today's FPGA session helped me develop a deeper understanding of the internal architecture of an FPGA.

In the previous FPGA session, I was introduced to its basic functionality and architecture. In this session, I gained more clarity about the individual building blocks and how they work together to implement digital hardware.

We discussed Configurable Logic Blocks, Look-Up Tables, Flip-Flops, programmable interconnects, routing, I/O blocks, hardened resources and different types of memory.

## Topics Covered

- FPGA architecture
- Basic building blocks of an FPGA
- Configurable Logic Blocks (CLBs)
- Look-Up Tables (LUTs)
- Flip-Flops (FFs)
- Programmable interconnects
- Routing
- Switch matrices
- Input/Output blocks
- Hardened resources
- Types of memory in FPGA

## What Is an FPGA?

FPGA stands for Field Programmable Gate Array.

An FPGA is a semiconductor device that can be configured after manufacturing to implement different digital hardware functionalities.

The FPGA manufacturer provides the physical hardware resources. The user can configure these resources according to the required application.

An FPGA can be used to implement:

- Arithmetic circuits
- Digital signal processing systems
- Communication interfaces
- Image processing systems
- Custom processors
- Hardware accelerators
- Digital control systems
- Prototypes of ASIC designs

## Basic Architecture of an FPGA

An FPGA contains programmable logic resources, storage elements, routing resources and interfaces.

Different FPGA families may use different architectural names and arrangements.

The major building blocks are:

| Building Block | Function |
|----------------|----------|
| Configurable Logic Block | Provides programmable logic and storage resources |
| Look-Up Table | Implements combinational logic |
| Flip-Flop | Stores one bit of information |
| Programmable Interconnect | Connects hardware resources |
| Switch Matrix | Selects routing connections |
| I/O Block | Interfaces with external devices |
| Block RAM | Provides dedicated memory |
| DSP Block | Performs specialised arithmetic operations |
| Clocking Resources | Distributes and manages clock signals |

## 1. Configurable Logic Block (CLB)

A Configurable Logic Block is a fundamental programmable logic resource in many FPGA architectures.

It contains hardware resources that can be configured to implement different digital functions.

Depending on the FPGA architecture, a CLB may contain:

- Look-Up Tables
- Flip-Flops
- Multiplexers
- Carry chains
- Local routing resources

### Why Is It Called Configurable?

The functionality of a logic block can be changed according to the configuration loaded into the FPGA.

For example, the available resources may be configured to implement:

- AND gate
- OR gate
- XOR gate
- Multiplexer
- Adder
- Comparator
- Register
- Counter

### My Understanding

A CLB provides resources for both processing and storing information.

The LUT performs combinational logic operations, while the flip-flop provides storage when required.

This helped me connect FPGA architecture with the processing and storage concepts discussed in the CEO sessions.

## 2. Look-Up Table (LUT)

A Look-Up Table is a programmable resource used to implement combinational logic functions.

A LUT stores output values corresponding to different input combinations.

The input signals determine which stored value is selected as the output.

### Example – Two-Input AND Gate

The truth table of an AND gate is:

| A | B | Output |
|---|---|--------|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

To implement this function, a two-input LUT can store the corresponding four output values.

| Input Address | Stored Value |
|---------------|--------------|
| 00 | 0 |
| 01 | 0 |
| 10 | 0 |
| 11 | 1 |

When the inputs are 11, the LUT selects the stored value 1.

When any other input combination is applied, the LUT selects 0.

### Implementing an OR Gate

The same LUT can be configured with different stored values to implement an OR gate.

| A | B | Output |
|---|---|--------|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

This is one of the reasons an FPGA can implement different logic functions using the same physical resources.

## LUT Capacity

A LUT with N inputs requires 2^N stored truth-table values to represent an arbitrary single-output Boolean function.

| LUT Inputs | Input Combinations | Configuration Bits for Truth Table |
|------------|--------------------|------------------------------------|
| 2-input LUT | 4 | 4 |
| 3-input LUT | 8 | 8 |
| 4-input LUT | 16 | 16 |
| 5-input LUT | 32 | 32 |
| 6-input LUT | 64 | 64 |

A six-input LUT can implement any single-output Boolean function of up to six inputs.

### What I Found Interesting

Earlier, I understood logic functions mainly through individual gates.

Learning about LUTs helped me understand that a programmable device can implement a logic function by storing its truth table and selecting the required output.

## 3. Flip-Flops (FFs)

A flip-flop is a storage element used to retain one bit of information.

Flip-flops are important for implementing sequential circuits.

A commonly used flip-flop in FPGA architecture is the D flip-flop.

### Basic D Flip-Flop Behaviour

At the active clock edge, the value present at the D input is captured and made available at the Q output after a small clock-to-output delay.

| D Input | Clock Event | Next Q |
|---------|-------------|--------|
| 0 | Rising edge | 0 |
| 1 | Rising edge | 1 |
| X | No active edge | Previous Q |

This table assumes normal operation without an active reset or other control signals.

### Applications of Flip-Flops

- Registers
- Counters
- State machines
- Temporary data storage
- Pipeline stages
- Data synchronization
- Control logic

### Relationship Between LUT and Flip-Flop

A LUT can calculate a result using the current inputs.

A flip-flop can store that result at the active clock edge.

For example:

A = 1  
B = 1

The LUT performs an AND operation.

Result = 1

The flip-flop can capture this result on the next active clock edge and retain it until it is updated.

This is a simple example of processing and storing information inside an FPGA.

## 4. Programmable Interconnects

An FPGA contains a large number of logic blocks, memory resources and specialised hardware components.

These components must communicate with each other to implement a complete digital system.

Programmable interconnects provide the routing paths required to transfer signals between these resources.

### Why Are Interconnects Required?

Consider a circuit containing:

- An AND gate
- An OR gate
- A register

The output of the AND gate may need to be connected to the OR gate, and the output of the OR gate may need to be connected to the register.

The programmable interconnect resources allow these connections to be established according to the design requirements.

### Types of Routing Resources

- Local interconnects
- Short-distance routing
- Long-distance routing
- Global routing resources
- Dedicated clock routing

The exact routing structure depends on the FPGA family.

## 5. Switch Matrix

A switch matrix is a programmable switching structure that allows signals to be directed through different routing paths.

It helps determine which available routing segments are connected to each other.

Configuration information controls the programmable connections.

### Example

Suppose the output of one CLB must be connected to the input of another CLB.

The routing tool determines a suitable path through the available interconnect resources.

Programmable switches are configured to establish the required connection.

## Difference Between Interconnect and Switch Matrix

Initially, I had a doubt about whether a switch matrix and a programmable interconnect were the same.

I understood that the programmable interconnect is the overall network used to transfer signals, while a switch matrix is one of the structures used to establish connections within that network.

| Programmable Interconnect | Switch Matrix |
|---------------------------|---------------|
| Overall routing network | Programmable switching structure |
| Provides signal paths | Selects connections between paths |
| Includes wires and switching resources | Connects routing segments |
| Transfers signals between resources | Controls routing connectivity |

### Simple Analogy

A road network can be compared to the programmable interconnect.

A junction that directs vehicles towards different roads can be compared to a switch matrix.

The roads provide the available paths, while the junction determines how those paths are connected.

## 6. Routing

Routing is the process of establishing physical signal connections between hardware resources inside an FPGA.

After synthesis and placement, the FPGA implementation tool selects suitable routing resources to connect the required components.

### Placement

Placement determines where each logic or memory element is located within the available FPGA resources.

### Routing

Routing determines how the placed components are connected.

### Why Is Efficient Routing Important?

- Reduces unnecessary signal delay
- Helps meet timing requirements
- Minimises routing congestion
- Improves resource utilisation
- Helps achieve the required operating frequency
- Can reduce unnecessary power consumption

This topic was closely related to the discussion about wire delay in the previous session.

Even if a logic circuit performs the correct operation, inefficient routing can affect its overall timing performance.

## 7. Input/Output Blocks (IOBs)

Input/Output blocks provide an interface between the internal FPGA resources and external electronic components.

An FPGA communicates with external devices through its physical pins and associated I/O circuitry.

### External Components

- LEDs
- Push buttons
- Sensors
- Switches
- Displays
- External memory
- Microcontrollers
- Communication devices

### Functions of I/O Blocks

- Receiving external input signals
- Driving output signals
- Supporting bidirectional communication
- Configuring supported I/O voltage standards
- Controlling output drive strength
- Supporting input and output registers where available

### Example – LED Control

Consider a simple FPGA design where a push button controls an LED.

- The push button provides an input signal.
- An input block receives the signal.
- The internal logic processes the input.
- The output block drives the LED signal.

This helped me understand how internal digital functionality interacts with the external environment.

## 8. Hardened Resources

Hardened resources are dedicated hardware blocks built into an FPGA during manufacturing.

They are designed to perform particular functions efficiently.

Although these blocks often have configurable operating modes, their underlying hardware structure is fixed.

### Examples of Hardened Resources

- DSP blocks
- Block RAM
- High-speed serial transceivers
- Phase-Locked Loops (PLLs)
- Dedicated processor cores in some SoC FPGAs
- PCI Express controllers in supported devices
- Dedicated memory controllers in some FPGA families

## Why Are Hardened Resources Required?

Although many functions can be implemented using programmable logic, implementing complex operations entirely through LUTs and flip-flops may consume a large number of resources.

Dedicated hardware blocks can provide:

- Higher performance
- Lower resource consumption
- Improved power efficiency
- Reduced routing requirements
- Efficient implementation of specialised operations

### Example – Multiplication

A multiplication circuit can be implemented using LUTs and other logic resources.

However, many FPGAs contain dedicated DSP blocks that can perform multiplication efficiently.

Using these dedicated blocks can reduce the number of general-purpose logic resources required.

## Soft Logic vs Hardened Resources

| Soft Logic | Hardened Resources |
|------------|--------------------|
| Implemented using programmable resources | Physically built into the FPGA |
| Highly flexible functionality | Designed for specific operations |
| Uses LUTs, flip-flops and routing | Uses dedicated hardware circuitry |
| May require more resources for complex operations | Often more efficient for supported operations |
| Example – Custom counter | Example – Dedicated DSP multiplier |

## 9. Types of Memory in FPGA

An FPGA requires memory for different purposes, including data storage, configuration and intermediate result storage.

### Flip-Flop-Based Storage

Each flip-flop stores one bit of information.

Multiple flip-flops can be combined to create registers.

Examples:

- 8 flip-flops can store 8 bits.
- 16 flip-flops can store 16 bits.
- 32 flip-flops can store 32 bits.

This type of storage is useful for small amounts of data that must be accessed directly by logic.

### Distributed RAM

In supported FPGA architectures, some LUT resources can be configured as small memory blocks.

This is commonly referred to as distributed RAM.

Applications include:

- Small buffers
- Small lookup tables
- Temporary data storage
- Small register files

### Block RAM (BRAM)

Block RAM is a dedicated on-chip memory resource available in many FPGAs.

It provides a more efficient way to store larger amounts of data compared with using individual flip-flops.

Applications include:

- FIFO buffers
- Image buffers
- Data storage
- Processor memory
- Intermediate computation results

### UltraRAM (URAM)

UltraRAM is a high-capacity dedicated on-chip memory resource available in certain AMD/Xilinx FPGA families.

It is useful for applications that require larger amounts of internal memory.

Applications include:

- Large data buffers
- Image and video processing
- Machine learning applications
- High-throughput computation

### Configuration Memory

Configuration memory stores the information that determines how the programmable resources of an FPGA operate.

This information may determine:

- LUT truth-table contents
- Routing connections
- Logic block configuration
- I/O settings
- Operating modes of configurable resources

In SRAM-based FPGAs, configuration information is volatile and must be loaded again after power is removed.

Other FPGA technologies may use non-volatile flash or antifuse-based configuration.

## Comparison of FPGA Memory Resources

| Memory Type | Primary Purpose |
|-------------|-----------------|
| Flip-Flops | Individual bits and registers |
| Distributed RAM | Small local memory |
| Block RAM | Larger dedicated on-chip storage |
| UltraRAM | High-capacity storage in supported devices |
| Configuration Memory | Configuring FPGA functionality |
| External Memory | Large storage requirements outside the FPGA |

## How All FPGA Building Blocks Work Together

Consider implementing a simple two-input addition operation inside an FPGA.

### Step 1 – Input

The input values enter the FPGA through the I/O blocks.

### Step 2 – Routing

The programmable interconnect carries the input signals to the required logic resources.

### Step 3 – Processing

LUTs and dedicated carry-chain resources perform the addition.

### Step 4 – Storage

Flip-flops store the result if a registered output is required.

### Step 5 – Output

The result travels through the routing resources to the output block and becomes available externally.

This example helped me understand how the individual building blocks work together to perform a complete operation.

## Relationship Between Verilog and FPGA

The Verilog session and FPGA session helped me connect hardware description with physical hardware implementation.

| Verilog Description | Possible FPGA Implementation |
|---------------------|------------------------------|
| AND, OR, XOR operations | LUTs |
| Multiplexer | LUTs or dedicated multiplexers |
| Clocked register | Flip-Flops |
| Addition | LUTs and carry chains |
| Multiplication | DSP blocks or programmable logic |
| Memory array | BRAM, distributed RAM or registers |
| Signal connections | Routing resources and interconnects |
| Top-level input and output | I/O blocks when connected to physical pins |

The exact hardware implementation is determined by the synthesis and implementation tools based on the design and available resources.

## FPGA Design Flow

The overall FPGA design flow consists of:

1. Understanding the design requirements
2. Writing RTL code using Verilog
3. Performing functional simulation
4. Synthesising the design
5. Generating a netlist
6. Mapping the design to FPGA resources
7. Placement
8. Routing
9. Timing analysis
10. Bitstream generation
11. FPGA configuration
12. Hardware testing and validation

## Questions I Want to Explore Further

- How does a synthesis tool decide how many LUTs are required?
- How are LUT configuration values generated?
- How does an FPGA retain its configuration?
- What happens when all available LUTs are occupied?
- How does routing congestion affect performance?
- How does the tool choose between BRAM and distributed RAM?
- Can the same functionality be implemented using fewer resources?
- How does FPGA architecture affect power consumption?
- How are timing violations identified and corrected?
- How can an FPGA design be verified before hardware implementation?

## My Learning Experience

Today's FPGA session helped me connect several concepts that I had learnt during the previous sessions.

The CEO session introduced me to processing and storage.

The Verilog session helped me understand how hardware functionality can be described using code.

The doubt-clearing session introduced me to the importance of timing and delay.

Finally, the FPGA session helped me understand how these concepts are implemented using actual hardware resources.

One of the most interesting things I learnt was how an FPGA can perform different operations using the same physical hardware by changing its configuration.

I also gained a clearer understanding of the difference between programmable interconnects and switch matrices, which was one of my earlier doubts.

## Key Takeaways

- CLBs provide programmable logic and storage resources.
- LUTs implement combinational logic functions.
- Flip-flops provide storage.
- Programmable interconnects enable communication between hardware blocks.
- Switch matrices establish routing connections.
- I/O blocks connect the FPGA with external devices.
- Hardened resources improve efficiency for specialised operations.
- Different memory resources serve different storage requirements.
- Placement and routing influence timing performance.
- Verilog descriptions can be mapped to physical FPGA resources through synthesis and implementation.