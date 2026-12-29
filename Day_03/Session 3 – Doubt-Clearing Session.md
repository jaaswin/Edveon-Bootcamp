# Session 3 – Doubt-Clearing Session

**Date:** 29 December 2026  
**Bootcamp:** Edveon DV Bootcamp – Batch 2

## Overview

After completing the self-learning session, I had a better understanding of the concepts discussed during the CEO session. However, I still had a few questions regarding how these concepts work practically inside a chip.

The doubt-clearing session gave me an opportunity to revisit those concepts and understand them from different perspectives.

Listening to the questions raised by other participants also helped me identify areas that I had not thought about during my self-learning.

## Major Areas of Focus

- Functionality of analog and digital circuits
- Processing and storage inside a chip
- Importance of memory elements
- Relationship between hardware and software
- Practical applications of digital circuits
- Semiconductor industry terminology
- Training and inference in AI

## Concepts I Revisited

### 1. How Can a Chip Be Compared to a Function Call?

One of the concepts I revisited was the comparison between a hardware chip and a software function.

A software function generally receives input arguments, performs an operation and returns an output.

Similarly, a chip receives signals through its input pins, performs its designed functionality and produces signals through its output pins.

### Software Example

Consider a simple addition function:

    def add(a, b):
        return a + b

Here:

- a and b are the inputs.
- Addition is the processing operation.
- The returned value is the output.

### Hardware Example

An adder circuit receives two binary inputs, performs addition using logic gates and produces the binary result.

| Software Function | Hardware Chip |
|-------------------|---------------|
| Function arguments | Input pins |
| Function logic | Internal circuitry |
| Return value | Output pins |
| Function behaviour | Hardware functionality |

This comparison helped me understand a chip from a functional perspective.

However, hardware can continuously respond to input changes and perform multiple operations concurrently, depending on its design.

## 2. Does Every Digital Circuit Require Storage?

This was one of the questions that made me think more deeply about digital circuit functionality.

A digital circuit can perform processing without storing any previous information.

For example:

- AND gate
- OR gate
- Multiplexer
- Decoder
- Combinational adder

These circuits produce outputs based on their current inputs.

However, when a system needs to remember information, maintain its state or perform operations across multiple stages, storage becomes necessary.

### My Understanding

Processing and storage are fundamental capabilities of digital systems, but every individual digital circuit does not necessarily require both.

## 3. Difference Between Storage and Feedback

Initially, I associated storage mainly with feedback.

While revisiting this concept, I understood that storage and feedback have different purposes.

### Storage

Storage is the ability to retain information.

Examples include:

- Storing input values
- Holding calculation results
- Retaining configuration information
- Saving intermediate data
- Maintaining the current state

### Feedback

Feedback occurs when an output or a derived signal is returned to influence a subsequent or current operation.

For example, in a counter, the current stored count is used to calculate the next count.

A system can store information without feeding that information back into the same processing operation.

This distinction helped me understand why storage is used in many different digital hardware applications.

## 4. How Do Analog and Digital Circuits Work Together?

I revisited the relationship between analog and digital circuits using practical examples.

Consider a digital temperature monitoring system.

- A temperature sensor detects the physical temperature.
- The sensor produces an electrical signal.
- An analog circuit conditions the signal.
- An ADC converts the signal into digital information.
- A digital circuit processes the information.
- The result is displayed or stored.

Through this example, I understood how physical information is captured, converted and processed by electronic systems.

## 5. Understanding Hardware at Different Levels

Another important understanding I developed was how different hardware components are connected at various levels of abstraction.

### Transistor Level

Transistors control electrical current and implement switching operations.

### Gate Level

Multiple transistors are connected to form logic gates such as AND, OR and NOT.

### Functional Block Level

Logic gates and storage elements are combined to create functional blocks such as:

- Adders
- Registers
- Counters
- Multiplexers
- Arithmetic Logic Units

### System Level

Multiple functional blocks are integrated to form complex systems such as:

- Processors
- Microcontrollers
- Digital signal processors
- System-on-Chip (SoC)

This helped me understand how complex hardware functionality can be built using fundamental electronic components.

## 6. Understanding Semiconductor Terminology

I revisited why different terms are used to describe the chip industry.

- Semiconductor refers to a category of materials with controllable electrical conductivity.
- Silicon is a commonly used semiconductor material in chip manufacturing.
- VLSI refers to the integration of a very large number of transistors into a single integrated circuit.
- An integrated circuit is a physical electronic circuit containing interconnected components on a semiconductor substrate.

I understood that these terms are related, but each represents a different aspect of the technology.

## Learning Through Other Participants

One of the benefits of this session was listening to the questions raised by other participants.

Sometimes, I understood a concept from one perspective, but another person's question made me think about a different possibility.

This helped me realise that understanding a concept also involves being able to explain:

- Why it is required
- How it works
- Where it is used
- What happens when it is removed
- Whether an alternative approach is possible
- What limitations exist

## Questions I Want to Explore Further

- How does a processor decide which information should be stored in registers?
- How is data transferred between different hardware blocks?
- How does a chip manage components operating at different speeds?
- How are processing and storage resources distributed inside an FPGA?
- How do hardware requirements change between AI training and inference?
- How does a design verification engineer verify the functionality of a complex chip?

## My Experience

This session was helpful because it allowed me to revisit the areas where I was still uncertain after my self-learning.

I also understood the importance of asking questions, even when they appear to be basic. A simple question about why storage is required led me to explore memory, registers, buffering, synchronization and digital circuit architecture.

I realised that asking the right questions can help me understand a topic much more deeply.

## Key Takeaways

- Every digital circuit does not necessarily require storage.
- Storage and feedback serve different purposes.
- Hardware functionality can be understood at different levels of abstraction.
- Analog and digital circuits work together in many electronic systems.
- Listening to others' questions helps identify gaps in my own understanding.
- Understanding why a concept is required is as important as knowing its definition.