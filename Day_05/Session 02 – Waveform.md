# Session 02 – Waveform Analysis and Data Valid Protocol

## Overview

Today's waveform session introduced me to the concept of timing diagrams and how digital signals behave with respect to time and clock cycles.

We started with the working of a D Flip-Flop and gradually moved towards understanding the Data Valid Protocol.

Different scenarios involving continuous valid inputs, separated valid inputs and reset conditions were discussed.

This session was particularly helpful in developing my ability to read and interpret waveforms from a Design Verification perspective.

## Topics Covered

- Introduction to waveforms
- Timing diagrams
- Clock signals
- Rising and falling edges
- D Flip-Flop
- Reset behaviour
- Data Valid Protocol
- Continuous valid input
- Intermittent valid input
- Reset during data transfer
- Expected output analysis

## What Is a Waveform?

A waveform is a graphical representation of how a signal changes with respect to time.

In digital electronics, waveforms are used to represent logic states and transitions between them.

A waveform helps us understand:

- When a signal changes
- How long a signal remains HIGH or LOW
- When input data is captured
- When output data becomes available
- How different signals interact
- Whether a circuit behaves correctly

## What Is a Timing Diagram?

A timing diagram represents multiple signals along a common time axis.

It helps us analyse the relationship between different signals in a digital circuit.

Some commonly observed signals are:

| Signal | Description |
|--------|-------------|
| clk | Clock signal |
| reset | Reset signal |
| data_in | Input data |
| valid_in | Input data validity |
| data_out | Output data |
| valid_out | Output data validity |

Timing diagrams are particularly useful for understanding sequential circuits and communication protocols.

## Understanding the Clock Signal

A clock is a periodic signal used to coordinate operations in synchronous digital circuits.

### Rising Edge

The transition of a clock signal from Logic 0 to Logic 1 is called a rising edge or positive edge.

### Falling Edge

The transition of a clock signal from Logic 1 to Logic 0 is called a falling edge or negative edge.

### Clock Period

The time between two consecutive rising edges or two consecutive falling edges is called the clock period.

### Clock Frequency

Clock frequency represents the number of clock cycles occurring in one second.

Frequency = 1 / Time Period

For example:

Clock period = 10 ns

Clock frequency = 100 MHz

## Understanding the D Flip-Flop

A D Flip-Flop is a sequential storage element capable of storing one bit of information.

In a positive-edge-triggered D Flip-Flop, the input is captured at the rising edge of the clock.

The captured value is retained until the next active clock edge, assuming no reset or other control operation occurs.

### Important Signals

| Signal | Function |
|--------|----------|
| D | Data input |
| CLK | Clock input |
| Q | Stored output |
| Reset | Initialises the stored value |

## Working of a D Flip-Flop

Consider a positive-edge-triggered D Flip-Flop.

| Rising Edge | D Input | Q After Edge |
|-------------|---------|--------------|
| 1 | 0 | 0 |
| 2 | 1 | 1 |
| 3 | 1 | 1 |
| 4 | 0 | 0 |
| 5 | 1 | 1 |

Even if the input changes between two rising edges, the output retains its previously captured value until the next active edge.

### My Understanding

The D Flip-Flop captures data at a particular clock event and stores it.

This helped me understand why input and output waveforms may look different even when they belong to the same circuit.

## Understanding Reset

A reset signal is used to initialise a digital circuit to a known state.

Without proper initialisation, storage elements may begin simulation with unknown values.

### Synchronous Reset

A synchronous reset affects the stored output at the active clock edge.

### Asynchronous Reset

An asynchronous reset can affect the stored output independently of the clock edge.

| Synchronous Reset | Asynchronous Reset |
|-------------------|--------------------|
| Requires an active clock edge | Can act independently of the clock |
| Checked during clock events | Responds to reset assertion |
| Commonly described inside clocked logic | Included in the event sensitivity list |

## What Is a Protocol?

A protocol is a set of rules that defines how information is communicated between components.

These rules may specify:

- When data can be transferred
- When data is valid
- Which component sends the data
- Which component receives the data
- How reset is handled
- How signals behave during inactive cycles

## Data Valid Protocol

The Data Valid Protocol uses a valid signal to indicate whether the corresponding data should be considered meaningful.

The data bus may contain a value during every clock cycle, but every value does not necessarily represent a valid transaction.

### Important Signals

| Signal | Purpose |
|--------|---------|
| clk | Synchronises operations |
| reset | Initialises the circuit |
| data_in | Carries input information |
| valid_in | Indicates valid input data |
| data_out | Carries output information |
| valid_out | Indicates valid output data |

### Basic Understanding

- valid_in = 1 indicates that the input data is valid.
- valid_in = 0 indicates that the input data should be ignored for that transaction.
- valid_out = 1 indicates that the output data is valid.
- valid_out = 0 indicates that the output data should not be treated as a valid transaction.

## Waveform Scenarios

The following examples illustrate a simple registered Data Valid Protocol.

For these examples, I have assumed:

- Positive-edge-triggered operation
- Active-high synchronous reset
- One registered stage
- Reset has priority over valid input
- Output data retains its previous value during invalid cycles
- The receiver is always ready

The actual behaviour depends on the design specification.

The tables show input and output values observed immediately before each rising edge. An input captured at one edge appears as the registered output before the next edge.

## Scenario 1 – Continuous Valid Input

In this scenario, valid_in remains HIGH for multiple consecutive clock cycles.

| Cycle | Reset | Valid In | Data In | Valid Out | Data Out |
|-------|-------|----------|---------|-----------|----------|
| 1 | 1 | 0 | - | X | X |
| 2 | 0 | 1 | 10 | 0 | 0 |
| 3 | 0 | 1 | 20 | 1 | 10 |
| 4 | 0 | 1 | 30 | 1 | 20 |
| 5 | 0 | 1 | 40 | 1 | 30 |
| 6 | 0 | 0 | - | 1 | 40 |
| 7 | 0 | 0 | - | 0 | 40 |

### Observation

- Input data is accepted in consecutive clock cycles.
- Valid output data is produced in consecutive cycles.
- The order of the data is maintained.
- The registered stage introduces latency.

## Scenario 2 – Separated Valid Inputs

In this scenario, valid input data is provided with gaps between transactions.

| Cycle | Reset | Valid In | Data In | Valid Out | Data Out |
|-------|-------|----------|---------|-----------|----------|
| 1 | 1 | 0 | - | X | X |
| 2 | 0 | 1 | 10 | 0 | 0 |
| 3 | 0 | 0 | 20 | 1 | 10 |
| 4 | 0 | 1 | 30 | 0 | 10 |
| 5 | 0 | 0 | 40 | 1 | 30 |
| 6 | 0 | 1 | 50 | 0 | 30 |
| 7 | 0 | 0 | - | 1 | 50 |

### Observation

- Only data associated with valid_in = 1 is accepted.
- Data values 20 and 40 are ignored.
- The gaps between valid transactions are reflected in valid_out.
- A value on the data bus does not automatically represent a valid transaction.

## Scenario 3 – Reset During Data Transfer

In this scenario, reset is asserted while valid data is being provided.

| Cycle | Reset | Valid In | Data In | Valid Out | Data Out |
|-------|-------|----------|---------|-----------|----------|
| 1 | 1 | 0 | - | X | X |
| 2 | 0 | 1 | 10 | 0 | 0 |
| 3 | 0 | 1 | 20 | 1 | 10 |
| 4 | 1 | 1 | 30 | 1 | 20 |
| 5 | 0 | 1 | 40 | 0 | 0 |
| 6 | 0 | 0 | - | 1 | 40 |

### Observation

- Reset takes priority at the fourth rising edge.
- Input data 30 is ignored.
- The registered output returns to its reset state.
- Normal operation resumes after reset is released.

## Scenario 4 – Multiple Reset Conditions

In this scenario, reset is asserted at different points during operation.

| Cycle | Reset | Valid In | Data In | Valid Out | Data Out |
|-------|-------|----------|---------|-----------|----------|
| 1 | 1 | 0 | - | X | X |
| 2 | 0 | 1 | 5 | 0 | 0 |
| 3 | 0 | 1 | 10 | 1 | 5 |
| 4 | 1 | 0 | - | 1 | 10 |
| 5 | 0 | 1 | 15 | 0 | 0 |
| 6 | 1 | 1 | 20 | 1 | 15 |
| 7 | 0 | 1 | 25 | 0 | 0 |
| 8 | 0 | 0 | - | 1 | 25 |

### Observation

The design should respond consistently whenever reset is asserted and should resume normal operation according to the specification.

## Scenario 5 – Data Changes While Valid Is LOW

One interesting situation is when the input data continuously changes while valid_in remains LOW.

| Cycle | Valid In | Data In | Expected Input Behaviour |
|-------|----------|---------|--------------------------|
| 1 | 0 | 10 | Ignore |
| 2 | 0 | 20 | Ignore |
| 3 | 0 | 30 | Ignore |
| 4 | 1 | 40 | Accept |
| 5 | 0 | 50 | Ignore |

Only the value 40 represents a valid transaction.

This helped me understand the difference between the presence of data and the validity of data.

## Latency and Throughput

### Latency

Latency is the time or number of clock cycles taken for an accepted input transaction to produce its corresponding output.

### Throughput

Throughput represents the rate at which a system can process or deliver valid transactions.

A pipelined circuit may have multiple cycles of latency while still accepting and producing one transaction per clock cycle.

## How I Approach a Timing Diagram

While analysing a waveform, I want to follow these steps:

1. Identify the clock signal.
2. Identify the active clock edge.
3. Understand the reset condition.
4. Identify input and output signals.
5. Check when valid_in is asserted.
6. Determine which data is accepted.
7. Identify the expected latency.
8. Calculate the expected output.
9. Compare expected and observed behaviour.
10. Identify any unexpected transitions.

## Importance in Design Verification

Waveform analysis is an important skill for a Design Verification Engineer.

It helps an engineer identify:

- Incorrect output data
- Missing transactions
- Unexpected transactions
- Incorrect reset behaviour
- Incorrect latency
- Data duplication
- Data ordering issues
- Protocol violations

## Questions I Want to Explore Further

- What happens if valid_in and reset are asserted simultaneously?
- Can data change when valid_in is LOW?
- What happens if the receiver is not ready?
- What is the difference between valid and ready signals?
- How can a testbench automatically verify waveform behaviour?
- How can assertions be used to verify a protocol?
- What happens when the design has multiple clock domains?

## My Learning Experience

This session was particularly helpful because we worked through different waveform scenarios instead of studying only a single example.

Initially, understanding the relationship between input data, valid signals, reset and output data required careful observation.

As we explored different scenarios, I became more comfortable tracing the signals clock cycle by clock cycle.

I also realised that a verification engineer must think about normal operation as well as unexpected combinations of inputs and control signals.

## Key Takeaways

- A D Flip-Flop captures information at its active clock edge.
- Reset initialises a circuit to a defined state.
- A valid signal determines whether data represents a meaningful transaction.
- Different input scenarios produce different waveform behaviour.
- Timing diagrams help analyse sequential circuit functionality.
- Waveform analysis is an essential skill in Design Verification.