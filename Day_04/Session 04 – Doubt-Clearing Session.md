# Session 04 – Doubt-Clearing Session

## Overview

Today's doubt-clearing session was particularly helpful in understanding the concept of delay in digital circuits.

I had several questions about why delay occurs, how it affects the output of a circuit and the differences between various types of delay.

Thirunavukarasu Sir explained these concepts in a simple and understandable manner. He also addressed our doubts regarding Verilog and helped us understand the concepts more clearly.

## Topics Covered

- Delay in digital circuits
- Switch delay
- Gate delay
- Wire delay
- Path delay
- Propagation delay
- Factors affecting delay
- Verilog-related doubts
- Difference between hardware delay and simulation delay

## Understanding Delay

Delay is the time taken for a change in an input signal to produce its corresponding effect at the output.

While studying digital electronics, we usually focus on truth tables and Boolean expressions.

For example, we know that an AND gate produces an output of 1 when both inputs are 1.

However, in a physical circuit, the output requires some time to reach its expected value.

This is because digital circuits are physically implemented using transistors and interconnecting wires, which have electrical properties.

## Why Does Delay Occur?

Some of the fundamental reasons for delay are:

- Transistor switching characteristics
- Charging and discharging of capacitance
- Resistance of interconnecting wires
- Length of interconnections
- Number of logic stages
- Output loading
- Supply voltage
- Operating temperature

Even though digital signals are represented using binary values, the physical transition between logic levels occurs through electrical changes.

## 1. Switch Delay

A transistor acts as an electronic switch in a digital circuit.

When a control signal changes, the transistor requires a certain amount of time to change its conducting state.

This switching process contributes to the overall delay of the circuit.

### Example

Consider a transistor used as a switch.

When the gate voltage changes:

- The electrical condition of the transistor changes.
- A conducting channel may form or disappear.
- Current flow changes.
- Connected capacitances charge or discharge.
- The corresponding output voltage changes.

These processes require a finite amount of time.

### My Understanding

Even the smallest switching component inside a chip contributes to its timing behaviour.

## 2. Gate Delay

Gate delay is the time taken for a change at the input of a logic gate to produce a corresponding change at its output.

Logic gates are constructed using transistors.

Therefore, transistor switching behaviour and connected electrical loads influence gate delay.

### Example – NOT Gate

Consider an inverter with a hypothetical propagation delay of 2 ns.

Initially:

- Input = 0
- Output = 1

At 10 ns, the input changes from 0 to 1.

The output changes from 1 to 0 at approximately 12 ns.

| Time | Input | Output |
|------|-------|--------|
| 0 ns | 0 | 1 |
| 10 ns | 1 | 1 |
| 12 ns | 1 | 0 |

The time difference between the input transition and the output transition is 2 ns in this simplified example.

## 3. Wire Delay

Wire delay is the time taken for a signal to propagate through an interconnection between hardware components.

Initially, I thought wires simply transferred signals immediately from one component to another.

However, physical wires possess electrical properties such as resistance and capacitance.

These properties influence how quickly the voltage at the receiving end changes.

### Factors Affecting Wire Delay

- Length of the wire
- Width and thickness of the wire
- Material used
- Resistance
- Capacitance
- Distance between neighbouring wires
- Number of connected loads

### Example

Consider two logic gates connected through a long interconnection.

Even after the first gate produces its output, the signal requires some time to reach the input of the next gate.

This additional time contributes to wire delay.

In modern integrated circuits, interconnect delay can contribute significantly to the overall timing of a design.

## 4. Path Delay

Path delay is the total propagation delay associated with a signal travelling through a particular path in a circuit.

A path may contain multiple logic gates and interconnecting wires.

### Example

Consider a signal passing through three logic gates.

| Component | Assumed Delay |
|-----------|---------------|
| AND Gate | 2 ns |
| Wire 1 | 1 ns |
| OR Gate | 3 ns |
| Wire 2 | 1 ns |
| NOT Gate | 1 ns |

Total Path Delay = 2 + 1 + 3 + 1 + 1

**Total Path Delay = 8 ns**

This example helped me understand how individual gate and wire delays accumulate along a signal path.

## Difference Between Types of Delay

| Type of Delay | Description |
|---------------|-------------|
| Switch Delay | Time associated with switching a transistor |
| Gate Delay | Time for a logic gate to respond to an input change |
| Wire Delay | Time for a signal to propagate through an interconnection |
| Path Delay | Total delay along a particular signal path |

Switching delay contributes to gate delay. Gate delays and interconnect delays contribute to the overall path delay.

Therefore, these delays should not all be added independently without considering what each measurement already includes.

## Propagation Delay

Propagation delay is a general term used to describe the time difference between an input transition and its corresponding output transition.

There are two commonly measured propagation delays.

### High-to-Low Propagation Delay

tPHL represents the time associated with an output transition from HIGH to LOW.

### Low-to-High Propagation Delay

tPLH represents the time associated with an output transition from LOW to HIGH.

These delays may have different values because the charging and discharging characteristics of a circuit can differ.

A commonly used average propagation delay is:

tpd = (tPHL + tPLH) / 2

## Critical Path

While exploring the concept of path delay, I also understood the importance of the critical path.

A digital circuit may contain multiple paths through which signals travel.

The critical path is the path that most severely limits the timing performance of a design.

### Example

| Path | Total Delay |
|------|-------------|
| Path A | 5 ns |
| Path B | 8 ns |
| Path C | 12 ns |
| Path D | 7 ns |

Assuming identical timing requirements, Path C is the critical path because it has the longest delay.

The circuit must allow sufficient time for this path to complete its operation.

## Relationship Between Delay and Clock Frequency

In a synchronous digital circuit, data must travel from one register through combinational logic and reach the next register within the required time.

A simplified timing relationship is:

Clock Period ≥ Clock-to-Q Delay + Combinational Path Delay + Setup Time

Additional timing margins and clock uncertainty must also be considered in practical designs.

### Example

Assume:

- Clock-to-Q delay = 1 ns
- Combinational path delay = 8 ns
- Setup time = 1 ns

Minimum clock period = 10 ns

Maximum theoretical clock frequency = 1 / 10 ns

**Maximum frequency = 100 MHz**

This helped me understand how circuit delay can limit the operating frequency of a digital system.

## Physical Delay vs Verilog Simulation Delay

Another concept I explored was the difference between actual hardware delay and delay introduced in Verilog simulation.

### Verilog Example

```verilog
`timescale 1ns/1ps

module and_delay (
    input wire a,
    input wire b,
    output wire y
);

    assign #5 y = a & b;

endmodule
```

In this example, the #5 represents a simulation delay of 5 ns for the continuous assignment.

However, this does not instruct a synthesis tool to manufacture an AND gate with exactly 5 ns of physical delay.

Actual hardware delay depends on:

- Semiconductor technology
- Logic implementation
- Physical placement
- Routing
- Loading conditions
- Operating conditions

This distinction helped me understand the difference between modelling hardware behaviour and implementing physical hardware.

## Clarification of Verilog Concepts

Apart from delay, the session also helped me revisit some of the fundamental concepts of Verilog.

### Module and Instance

A module defines a hardware component.

An instance represents a particular use of that module within another design.

### Wire and Reg

A wire represents a net connection, while a reg is a procedural variable.

The physical hardware created depends on the behaviour described by the code.

### Always Block

The always block is used to describe procedural hardware behaviour.

The sensitivity list determines when the block is evaluated.

### Testbench

A testbench provides input stimulus and observes the output of a design during simulation.

It helps identify whether the design behaves according to its expected functionality.

## Questions I Explored

- Can a physical logic gate have zero delay?
- Why does a wire introduce delay?
- Does increasing wire length increase delay?
- Which type of delay affects circuit performance the most?
- How does delay influence clock frequency?
- What happens when data arrives after the required time?
- Is Verilog simulation delay the same as physical hardware delay?
- How can engineers reduce delay in a digital circuit?

## Personal Appreciation

I would like to specially thank Thirunavukarasu Sir for the time and patience he took to explain these concepts.

Before this session, I had doubts about the differences between switch delay, gate delay, wire delay and path delay.

His way of explaining each concept individually helped me understand how they are connected and how they contribute to the overall delay of a digital circuit.

I particularly appreciated the way he addressed our questions and explained Verilog concepts in a simple and approachable manner.

This session gave me more confidence to ask questions whenever I find a concept difficult to understand.

## My Learning Experience

One of the most interesting things I learnt was that even a simple wire can influence the performance of a chip.

Earlier, I mainly focused on the logical correctness of digital circuits. After this session, I started thinking about when an output becomes available and whether it reaches its destination within the required time.

This introduced me to the importance of timing in digital design and verification.

## Key Takeaways

- Physical hardware cannot respond instantaneously.
- Transistor switching contributes to circuit delay.
- Logic gates introduce propagation delay.
- Interconnecting wires contribute to signal delay.
- Path delay depends on the gates and interconnections along the path.
- Timing constraints influence the maximum operating frequency.
- Simulation delay and physical hardware delay are different concepts.
- Both functional correctness and timing behaviour are important in hardware design.