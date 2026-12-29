# Session 2 – Self-Learning

**Date:** 29 December 2026  
**Bootcamp:** Edveon DV Bootcamp – Batch 2

## Overview

During the self-learning session, I revisited the concepts discussed in today's CEO session. My main focus was understanding how analog and digital circuits work inside a chip and why processing and storage are considered fundamental functions of digital systems.

I also explored a few additional topics that came to mind while going through the concepts, including transistors, USB detection, FPGA architecture and different ways of implementing a calculator using hardware.

## Topics Explored

- Analog and digital circuits inside a chip
- Processing and storage in digital systems
- Combinational and sequential circuits
- Importance of storage without feedback
- Basic working of a transistor
- USB device detection
- Hardware implementation of a calculator
- FPGA and microcontroller
- Parallel and sequential execution
- Training and inference in AI

## My Understanding

### 1. Analog and Digital Parts of a Chip

I started by exploring why many chips contain both analog and digital circuits and what responsibilities each of them has.

Most real-world physical quantities, such as temperature, sound and light, vary continuously. To interact with these quantities, electronic systems often require analog circuits.

The digital part performs operations on information represented in binary form.

| Analog Circuits | Digital Circuits |
|-----------------|------------------|
| Handle continuously varying signals | Handle discrete logic levels |
| Amplification | Arithmetic operations |
| Filtering | Logical operations |
| Signal conditioning | Data processing |
| Interface with physical signals | Data storage and control |

### Real-World Example – Smartphone

When we record our voice using a smartphone:

- The microphone converts sound into an electrical signal.
- Analog circuits amplify and condition the signal.
- An Analog-to-Digital Converter (ADC) converts it into digital data.
- The digital system processes and stores the information.
- During playback, the digital information is converted into an analog signal and reproduced through a speaker.

This example helped me understand how analog and digital circuits work together in a practical electronic system.

## 2. Processing and Storage

One of the main concepts I wanted to understand was why the digital part of a chip is often described in terms of processing and storing information.

### Processing

Processing involves performing an operation on the given input to obtain a required output.

Examples include:

- Addition and subtraction
- Multiplication and division
- Logical operations
- Data comparison
- Decision-making
- Data manipulation

Hardware components used for processing include:

- Logic gates
- Adders
- Multiplexers
- Comparators
- Arithmetic Logic Units (ALUs)
- Look-Up Tables (LUTs)

### Storage

Storage involves retaining information for a certain period so that it can be accessed whenever required.

Hardware components used for storage include:

- Latches
- Flip-Flops
- Registers
- RAM
- Cache memory

### Relationship Between Processing and Storage

Consider a simple mathematical operation:

A = 10  
B = 20  
C = A + B

Here:

- A and B can be stored in registers.
- An adder performs the addition.
- The result 30 can be stored in another register.

This helped me understand how processing and storage work together inside a digital system.

## 3. Why Is Storage Required Without Feedback?

This was one of the main questions I explored during my self-learning session.

Initially, I thought storage was required only when a previous output was used as an input for the next operation.

However, while exploring different examples, I understood that storage has several other purposes.

### Temporary Input Storage

In a calculator, when we enter the first number, it needs to be retained until the second number is entered.

### Intermediate Result Storage

Consider the expression:

(10 + 20) × (5 + 2)

The intermediate results are:

- 10 + 20 = 30
- 5 + 2 = 7
- 30 × 7 = 210

If these operations are performed in separate stages, the intermediate results can be stored until they are required.

### Output Storage

A digital system may complete an operation before another device is ready to receive the result.

Storage helps retain the output until it can be transferred.

### Buffering

Different hardware components may operate at different speeds.

For example, a processor may produce data faster than a communication interface can transmit it. A buffer temporarily stores the data and helps manage this speed difference.

### Synchronization and Pipelining

Registers can be placed between different processing stages to control when data moves from one stage to another.

This allows multiple stages to work on different inputs simultaneously.

### My Conclusion

Storage can be required for:

- Holding input data
- Saving intermediate results
- Retaining outputs
- Managing speed differences
- Synchronizing operations
- Maintaining the current state of a system

I also understood that storage is not compulsory for every digital circuit. A purely combinational circuit can produce an output directly from its current inputs.

## 4. Combinational and Sequential Circuits

To understand processing and storage more clearly, I explored the difference between combinational and sequential circuits.

| Parameter | Combinational Circuit | Sequential Circuit |
|-----------|-----------------------|--------------------|
| Output depends on | Current inputs | Current inputs and stored state |
| Memory | Not required | Required |
| Storage elements | Absent | Present |
| Clock | Not required | Commonly used |
| Examples | Adder, MUX, Decoder | Counter, Register, FSM |

### Combinational Circuit

An AND gate produces its output based on the current input values.

| A | B | Output |
|---|---|--------|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

The previous output does not affect the current operation.

### Sequential Circuit

A counter needs to remember its current count to determine the next count.

For example:

0 → 1 → 2 → 3 → 4 → 5

Without storing its current state, the counter cannot determine the next counting value correctly.

This helped me understand the importance of memory elements in digital circuit design.

## 5. Understanding a Transistor

I also explored how a transistor works because it is one of the fundamental building blocks of an integrated circuit.

A transistor can be used as an electronic switch or an amplifier.

In digital circuits, transistors are primarily used to control current flow and implement logic functions.

### MOSFET Terminals

A MOSFET has four terminals, although three of them are commonly highlighted in basic circuit discussions.

| Terminal | Function |
|----------|----------|
| Gate | Controls the formation of the conducting channel |
| Source | Supplies charge carriers to the channel |
| Drain | Receives charge carriers from the channel |
| Body | Influences the electrical characteristics of the device |

### Basic Working

In a typical enhancement-mode NMOS transistor:

- When the gate-to-source voltage is below the threshold voltage, the transistor is effectively OFF.
- When sufficient gate-to-source voltage is applied, a conducting channel forms.
- Current can then flow between the drain and source when an appropriate voltage difference exists.

By connecting multiple transistors, we can build logic gates, storage elements and complex digital circuits.

## 6. How Does a Chip Detect a USB Device?

Another question that came to my mind was how a computer identifies that a USB device has been connected.

I explored the basic detection process in USB 2.0.

### Basic Understanding

- A USB host monitors the electrical conditions of its data lines.
- When a USB device is connected, a pull-up resistor on the device changes the voltage level of one of the data lines.
- The host detects this electrical change.
- The host resets the device and begins communication.
- The device shares its identification and configuration information.
- The host configures the device for further communication.

This process is part of USB device detection and enumeration.

### What I Understood

The physical connection creates an electrical change that the hardware can detect. The digital controller then follows a communication protocol to identify and configure the connected device.

This helped me connect the concepts of analog electrical behaviour and digital decision-making.

## 7. Different Ways to Build a Calculator

I explored how the same calculator functionality can be implemented using different hardware approaches.

### Using Digital Logic Gates

A calculator can be designed using combinational and sequential circuits.

Some of the required components are:

- Adders
- Subtractors
- Multiplexers
- Registers
- Control circuits
- Display decoders

### Using a Microcontroller

A microcontroller can execute a program written in a language such as C to perform the required arithmetic operations.

The processor fetches, decodes and executes instructions to obtain the result.

### Using an FPGA

An FPGA can be configured using a Hardware Description Language such as Verilog.

Separate hardware modules can be designed for addition, subtraction, multiplication and other operations.

These modules can operate concurrently if the design provides separate hardware resources.

### Using an ASIC

An Application-Specific Integrated Circuit can be designed and manufactured specifically for calculator functionality.

This approach is suitable for applications where dedicated hardware and large-scale production are required.

## 8. FPGA vs Microcontroller

One of the questions I explored was whether a microcontroller executes operations sequentially while an FPGA executes operations in parallel.

| Parameter | Microcontroller | FPGA |
|-----------|-----------------|------|
| Architecture | Processor-based | Configurable hardware |
| Programming | C, C++, Assembly | Verilog, VHDL |
| Execution | Instruction-based | Hardware-based |
| Parallelism | Depends on available resources | Custom parallel hardware |
| Flexibility | Software modification | Hardware reconfiguration |
| Applications | Embedded control systems | Custom digital circuits |

### Example

Consider three independent operations:

- A + B
- C - D
- E × F

A simple single-core microcontroller may execute these operations through a sequence of instructions.

In an FPGA, separate hardware circuits can be implemented to perform these operations simultaneously.

However, I also understood that microcontrollers are not completely sequential. Timers, communication peripherals, DMA controllers and multiple processor cores can perform operations concurrently.

The actual execution depends on the hardware architecture and design.

## 9. Training and Inference in AI

I revisited the concepts of training and inference that were introduced during the CEO session.

### Training

Training is the process through which a machine learning model learns patterns from data.

During training:

- Input data is provided.
- The model generates predictions.
- The prediction error is calculated.
- Model parameters are updated.
- The process is repeated to improve performance.

### Inference

Inference is the process of using a trained model to generate predictions for new input data.

For example, in a handwritten digit recognition system:

- Training involves learning from thousands of handwritten digit images.
- Inference involves identifying a newly provided handwritten digit.

| Training | Inference |
|----------|-----------|
| Learns patterns from data | Applies learned patterns |
| Updates model parameters | Usually uses fixed parameters |
| Often requires extensive computation | Often optimised for fast responses |
| Performed during model development | Performed during model usage |

## Questions I Explored

- Why do many chips contain both analog and digital circuits?
- Can a digital circuit work without storage?
- Why is storage required when previous outputs are not needed?
- How does a transistor behave like a switch?
- How does a computer detect a connected USB device?
- Can the same functionality be implemented using different hardware architectures?
- Can a microcontroller perform parallel operations?
- How does an FPGA execute multiple operations simultaneously?
- What is the difference between training and inference in AI?

## What I Learned

Today's self-learning session helped me connect several concepts that I had previously studied as separate topics.

I understood how transistors form logic gates, how logic gates form processing circuits and how storage elements help build more complex digital systems.

I also realised that the same functionality can be implemented in different ways depending on the requirements of speed, power consumption, cost and flexibility.

The most interesting part of this session was exploring the reasons behind the concepts rather than simply remembering their definitions.