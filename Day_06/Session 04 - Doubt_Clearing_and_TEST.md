# Session 04 – Verilog Doubt-Clearing and Assessment

## Overview

Today's doubt-clearing session was particularly helpful in strengthening my understanding of Verilog.

Thirunavukkarasu Sir explained Verilog from the fundamentals and patiently addressed our doubts regarding module creation, coding constructs, testbench development and the behaviour of digital circuits.

Following the discussion, we had an assessment covering Verilog implementation, testbench development and timing diagram analysis.

## Topics Covered

- Revision of Verilog fundamentals
- Module declaration
- Input and output ports
- Wire and reg
- Continuous and procedural assignments
- Module instantiation
- Testbench development
- Demultiplexer implementation
- D Flip-Flop implementation
- Data Valid Protocol timing diagrams

## Revisiting Verilog from the Basics

One of the important things I understood during this session was the need to know the purpose of every statement written in a Verilog program.

Instead of memorising an entire program, I should be able to understand and explain each individual line.

For example:

- Why is a module required?
- Why are input and output ports declared?
- Why is wire used for a particular signal?
- Why is reg required inside a procedural block?
- Why is a sensitivity list required?
- Why do we instantiate a design inside a testbench?
- Why do we introduce delays while generating stimulus?

Understanding these questions makes it easier to write Verilog code independently.

## Assessment Topics

The assessment covered the following areas:

- Verilog code for a Demultiplexer
- Verilog code for a D Flip-Flop
- Testbench development
- Timing diagram for the Data Valid Protocol

The following examples document my understanding and revision of these topics.

## 1. Demultiplexer (DEMUX)

A demultiplexer is a combinational circuit that transfers a single input to one of multiple outputs based on a selection signal.

It performs the reverse data-routing function of a multiplexer.

### 1:2 Demultiplexer

A 1:2 demultiplexer contains:

- One data input
- One selection input
- Two outputs

### Truth Table

| Data In | Select | Y0 | Y1 |
|---------|--------|----|----|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

### Boolean Expressions

Y0 = D & ~sel

Y1 = D & sel

### Verilog Implementation

```verilog
module demux_1x2 (
    input wire d,
    input wire sel,
    output wire y0,
    output wire y1
);

    assign y0 = d & ~sel;
    assign y1 = d & sel;

endmodule
```

### Implementation Using Always Block

```verilog
module demux_1x2_always (
    input wire d,
    input wire sel,
    output reg y0,
    output reg y1
);

    always @(*) begin

        if (sel == 1'b0) begin
            y0 = d;
            y1 = 1'b0;
        end
        else begin
            y0 = 1'b0;
            y1 = d;
        end

    end

endmodule
```

### My Understanding

When the selection signal is 0, the input is transferred to y0.

When the selection signal is 1, the input is transferred to y1.

The unselected output remains 0 for this design.

## Demultiplexer Testbench

```verilog
`timescale 1ns/1ps

module demux_1x2_tb;

    reg d;
    reg sel;

    wire y0;
    wire y1;

    demux_1x2 DUT (
        .d(d),
        .sel(sel),
        .y0(y0),
        .y1(y1)
    );

    initial begin

        $monitor("Time=%0t d=%b sel=%b y0=%b y1=%b",
                 $time, d, sel, y0, y1);

        d = 0; sel = 0; #10;
        d = 0; sel = 1; #10;
        d = 1; sel = 0; #10;
        d = 1; sel = 1; #10;

        $finish;

    end

endmodule
```

### Expected Results

| Time (ns) | D | Select | Y0 | Y1 |
|-----------|---|--------|----|----|
| 0 | 0 | 0 | 0 | 0 |
| 10 | 0 | 1 | 0 | 0 |
| 20 | 1 | 0 | 1 | 0 |
| 30 | 1 | 1 | 0 | 1 |

## Multiplexer vs Demultiplexer

| Multiplexer | Demultiplexer |
|-------------|---------------|
| Multiple inputs | Single data input |
| Single output | Multiple outputs |
| Selects an input | Selects an output |
| Many-to-one | One-to-many |
| Used for data selection | Used for data distribution |

## 2. D Flip-Flop

A D Flip-Flop is a sequential circuit that stores one bit of information.

A positive-edge-triggered D Flip-Flop captures the value present at its D input during the rising edge of the clock.

The captured value remains available at the output until another active clock edge or an applicable reset event occurs.

### Signals

| Signal | Function |
|--------|----------|
| clk | Clock signal |
| resetn | Active-low reset |
| d | Data input |
| q | Stored output |

## Understanding Active-Low Reset

The signal resetn represents an active-low reset.

- resetn = 0 → Reset is asserted.
- resetn = 1 → Reset is released.

The letter n indicates that the signal is active at a LOW logic level.

## D Flip-Flop with Asynchronous Active-Low Reset

```verilog
module d_flipflop (
    input wire clk,
    input wire resetn,
    input wire d,
    output reg q
);

    always @(posedge clk or negedge resetn) begin

        if (!resetn)
            q <= 1'b0;
        else
            q <= d;

    end

endmodule
```

### Code Explanation

- posedge clk detects the rising edge of the clock.
- negedge resetn detects the assertion of active-low reset.
- !resetn checks whether reset is active.
- q is cleared when reset is asserted.
- During normal operation, q captures d at the rising clock edge.
- Non-blocking assignment is used to model sequential behaviour.

## D Flip-Flop with Synchronous Active-Low Reset

```verilog
module dff_sync (
    input wire clk,
    input wire resetn,
    input wire d,
    output reg q
);

    always @(posedge clk) begin

        if (!resetn)
            q <= 1'b0;
        else
            q <= d;

    end

endmodule
```

The difference is that synchronous reset affects the output only at the active clock edge.

## D Flip-Flop Testbench

```verilog
`timescale 1ns/1ps

module d_flipflop_tb;

    reg clk;
    reg resetn;
    reg d;

    wire q;

    d_flipflop DUT (
        .clk(clk),
        .resetn(resetn),
        .d(d),
        .q(q)
    );

    initial begin
        clk = 0;
    end

    always #5 clk = ~clk;

    initial begin

        $monitor("Time=%0t clk=%b resetn=%b d=%b q=%b",
                 $time, clk, resetn, d, q);

        resetn = 0;
        d = 0;

        #12;

        resetn = 1;
        d = 1;

        #10;

        d = 0;

        #10;

        d = 1;

        #10;

        resetn = 0;

        #10;

        resetn = 1;
        d = 0;

        #10;

        d = 1;

        #10;

        $finish;

    end

endmodule
```

## Expected Behaviour

| Time (ns) | Event | Resetn | D | Q After Event |
|-----------|-------|--------|---|---------------|
| 0 | Reset asserted | 0 | 0 | 0 |
| 5 | Rising edge | 0 | 0 | 0 |
| 12 | Reset released | 1 | 1 | 0 |
| 15 | Rising edge | 1 | 1 | 1 |
| 25 | Rising edge | 1 | 0 | 0 |
| 35 | Rising edge | 1 | 1 | 1 |
| 42 | Reset asserted | 0 | 1 | 0 |
| 45 | Rising edge | 0 | 1 | 0 |
| 55 | Rising edge | 1 | 0 | 0 |
| 65 | Rising edge | 1 | 1 | 1 |

## What Happens Before Reset?

At the beginning of a Verilog simulation, an uninitialised reg generally contains an unknown value represented by X.

This means the simulator does not have enough information to determine whether the stored logic value is 0 or 1.

Applying reset establishes a known initial state.

This is one of the reasons reset is important in sequential circuits.

## 3. Data Valid Protocol

The Data Valid Protocol uses a control signal to indicate whether the corresponding data represents valid information.

The important signals considered are:

- clk
- resetn
- data_in
- valid_in
- data_out
- valid_out

## Understanding the Protocol

For the following revision examples, I considered a registered design with:

- Positive-edge-triggered operation
- Active-low asynchronous reset
- One registered stage
- Reset priority over input data
- Output data retained during invalid cycles
- An always-ready receiver

The actual timing behaviour must follow the given design specification.

## Example RTL Implementation

```verilog
module data_valid_protocol (
    input wire clk,
    input wire resetn,
    input wire valid_in,
    input wire [7:0] data_in,

    output reg valid_out,
    output reg [7:0] data_out
);

    always @(posedge clk or negedge resetn) begin

        if (!resetn) begin
            valid_out <= 1'b0;
            data_out <= 8'b0;
        end
        else begin

            valid_out <= valid_in;

            if (valid_in)
                data_out <= data_in;

        end

    end

endmodule
```

## Timing Diagram Analysis

The following tables represent signal values immediately before each rising edge.

The registered output captured at one rising edge is visible before the following rising edge.

## Scenario 1 – Continuous Valid Input

| Cycle | Resetn | Valid In | Data In | Valid Out | Data Out |
|-------|--------|----------|---------|-----------|----------|
| 1 | 0 | 0 | - | 0 | 0 |
| 2 | 1 | 1 | 10 | 0 | 0 |
| 3 | 1 | 1 | 20 | 1 | 10 |
| 4 | 1 | 1 | 30 | 1 | 20 |
| 5 | 1 | 1 | 40 | 1 | 30 |
| 6 | 1 | 0 | - | 1 | 40 |
| 7 | 1 | 0 | - | 0 | 40 |

### Observation

The design accepts consecutive valid inputs and produces corresponding registered outputs in the same order.

## Scenario 2 – Separated Valid Inputs

| Cycle | Resetn | Valid In | Data In | Valid Out | Data Out |
|-------|--------|----------|---------|-----------|----------|
| 1 | 0 | 0 | - | 0 | 0 |
| 2 | 1 | 1 | 10 | 0 | 0 |
| 3 | 1 | 0 | 20 | 1 | 10 |
| 4 | 1 | 1 | 30 | 0 | 10 |
| 5 | 1 | 0 | 40 | 1 | 30 |
| 6 | 1 | 1 | 50 | 0 | 30 |
| 7 | 1 | 0 | - | 1 | 50 |

### Observation

Only data associated with valid_in = 1 is accepted.

The values 20 and 40 do not represent valid transactions.

## Scenario 3 – Reset During Data Transfer

| Cycle | Resetn | Valid In | Data In | Valid Out | Data Out |
|-------|--------|----------|---------|-----------|----------|
| 1 | 0 | 0 | - | 0 | 0 |
| 2 | 1 | 1 | 10 | 0 | 0 |
| 3 | 1 | 1 | 20 | 1 | 10 |
| 4 | 0 | 1 | 30 | 0 | 0 |
| 5 | 1 | 1 | 40 | 0 | 0 |
| 6 | 1 | 0 | - | 1 | 40 |

### Observation

When asynchronous reset is asserted, the outputs are cleared independently of the active clock edge.

Input data is ignored while reset remains active.

Normal operation resumes after reset is released and the next active clock edge occurs.

## Verification Scenarios

While analysing the Data Valid Protocol, I identified several scenarios that should be considered during verification.

| Test Scenario | Expected Behaviour |
|---------------|--------------------|
| Reset at startup | Outputs enter their reset state |
| Continuous valid input | Consecutive valid transactions |
| Intermittent valid input | Only valid transactions are accepted |
| Valid remains LOW | No valid output transactions after the pipeline clears |
| Reset during transfer | Outputs return to reset state |
| Valid and reset asserted together | Reset has priority |
| Data changes during invalid cycle | Invalid data is ignored |
| Maximum input value | Data is transferred correctly |
| Minimum input value | Zero is transferred as valid data when valid_in is HIGH |

## Importance of Waveform Analysis

Waveform analysis helps a verification engineer understand the behaviour of a design with respect to time.

While analysing a waveform, I need to observe:

- Clock edges
- Reset assertion and deassertion
- Input transitions
- Valid input cycles
- Output transitions
- Expected latency
- Missing or unexpected transactions
- Unknown signal values

A waveform can help identify where the design behaviour differs from the expected functionality.

## Personal Appreciation

I would like to express my sincere thanks to Thirunavukkarasu Sir for taking the time to explain Verilog from the fundamentals.

His explanation helped me understand the purpose of different coding constructs and how the design and testbench work together.

I particularly appreciated his patience in addressing our doubts and explaining the concepts in a way that was easy to follow.

Revisiting the fundamentals before the assessment helped me identify the areas where I needed more practice.

## My Assessment Experience

The assessment gave me an opportunity to evaluate my understanding of both combinational and sequential circuits.

Writing code for a demultiplexer helped me practise combinational logic.

Writing code for a D Flip-Flop helped me understand clock-dependent behaviour and reset conditions.

The timing diagram questions encouraged me to analyse signal behaviour one clock cycle at a time.

## Areas I Want to Improve

- Writing Verilog syntax without referring to notes
- Developing testbenches independently
- Understanding sensitivity lists
- Selecting appropriate assignment operators
- Handling different reset conditions
- Drawing accurate timing diagrams
- Identifying corner-case scenarios
- Predicting expected output behaviour

## My Learning Experience

Today's doubt-clearing session and assessment helped me understand the importance of practising Verilog regularly.

I realised that understanding a circuit theoretically and implementing it independently are different stages of learning.

I want to improve my ability to convert a given specification into a Verilog design, develop a suitable testbench and verify the functionality using different scenarios.

## Key Takeaways

- Understand the purpose of every Verilog statement.
- A demultiplexer distributes input data to a selected output.
- A D Flip-Flop stores data at an active clock edge.
- Reset establishes a known initial state.
- Testbenches provide stimulus and support verification.
- Timing diagrams help analyse sequential behaviour.
- Different reset and valid combinations must be considered during verification.
- Regular hands-on practice is essential for improving coding skills.