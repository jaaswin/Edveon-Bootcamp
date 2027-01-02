# Session 02 – Verilog Constructs and Testbench Development

## Overview

Today's Verilog session focused on understanding the coding constructs used in digital design and verification.

We revisited the implementation of a multiplexer and learnt how to develop a testbench to verify its functionality.

The session also covered the differences between initial and always blocks, wire and reg data types, continuous assignments, procedural blocks, blocking assignments and non-blocking assignments.

## Topics Covered

- Multiplexer implementation
- Testbench development
- Design Under Test (DUT)
- Verilog constructs
- Initial block
- Always block
- Continuous assignment
- Wire and reg
- Begin and end blocks
- Blocking assignment
- Non-blocking assignment
- Simulation and verification

## Understanding Design and Verification

### Design

Design involves describing the intended hardware functionality using a Hardware Description Language.

A design module contains:

- Input ports
- Output ports
- Internal signals
- Functional logic

### Verification

Verification involves checking whether the implemented design behaves according to its specification.

A verification environment provides input combinations, observes the outputs and compares them with the expected results.

| Design | Verification |
|--------|--------------|
| Implements functionality | Checks functionality |
| Contains hardware logic | Contains stimulus and checking logic |
| Commonly uses synthesizable constructs | Can use simulation-specific constructs |
| Represents the DUT | Tests the DUT |

## Multiplexer

A multiplexer is a combinational circuit that selects one input from multiple available inputs and transfers it to the output based on a selection signal.

### 2:1 Multiplexer

A 2:1 multiplexer consists of:

- Two data inputs
- One selection input
- One output

### Selection Table

| Select | Output |
|--------|--------|
| 0 | i0 |
| 1 | i1 |

### Boolean Expression

Y = (~sel & i0) | (sel & i1)

## Multiplexer Using Continuous Assignment

```verilog
module mux_2x1 (
    input wire i0,
    input wire i1,
    input wire sel,
    output wire y
);

    assign y = sel ? i1 : i0;

endmodule
```

### My Understanding

The conditional operator selects one of the two inputs according to the selection signal.

- When sel is 0, y receives i0.
- When sel is 1, y receives i1.

The output is continuously driven by the expression.

## Multiplexer Using Always Block

```verilog
module mux_2x1_always (
    input wire i0,
    input wire i1,
    input wire sel,
    output reg y
);

    always @(*) begin
        if (sel == 1'b0)
            y = i0;
        else
            y = i1;
    end

endmodule
```

This implementation describes combinational behaviour using a procedural block.

The output is declared as reg because it is assigned inside an always block in Verilog.

## Understanding Wire and Reg

### Wire

A wire represents a connection between hardware components.

It is commonly driven by:

- Continuous assignments
- Module outputs
- Gate primitives

```verilog
wire y;

assign y = a & b;
```

### Reg

A reg is a variable that can be assigned inside procedural blocks.

```verilog
reg y;

always @(*) begin
    y = a & b;
end
```

### Difference Between Wire and Reg

| Wire | Reg |
|------|-----|
| Represents a net | Represents a procedural variable |
| Driven by a source | Assigned inside procedural blocks |
| Used with assign | Used with always and initial |
| Commonly connects modules | Can describe combinational or sequential behaviour |

One important concept I understood is that declaring a signal as reg does not automatically create a physical register.

The hardware inferred depends on the behaviour described in the code.

## Continuous Assignment

The assign keyword is used to create a continuous assignment.

```verilog
assign y = a & b;
```

Whenever a value in the right-hand expression changes, the expression is evaluated and the output is updated.

Continuous assignments are commonly used for simple combinational circuits.

## Initial Block

An initial block begins execution once at the start of simulation.

It is commonly used in testbenches for:

- Initialising input signals
- Generating test cases
- Applying reset
- Controlling simulation
- Displaying results
- Terminating simulation

### Example

```verilog
initial begin

    a = 0;
    b = 0;

    #10;

    a = 1;
    b = 1;

    #10;

    $finish;

end
```

The statements inside this block are executed in sequence.

Initial blocks are primarily used for simulation, although some FPGA synthesis tools support particular initialisation constructs.

## Always Block

An always block repeatedly executes throughout simulation according to its event or timing controls.

### Combinational Always Block

```verilog
always @(*) begin
    y = a & b;
end
```

This block is evaluated whenever a relevant input signal changes.

### Sequential Always Block

```verilog
always @(posedge clk) begin
    q <= d;
end
```

This block is evaluated at every rising edge of the clock.

### Clock Generation in a Testbench

```verilog
initial clk = 0;

always #5 clk = ~clk;
```

With a time unit of 1 ns, this generates a clock with a period of 10 ns.

## Initial vs Always Block

| Initial Block | Always Block |
|---------------|--------------|
| Starts once at simulation time zero | Repeats throughout simulation |
| Commonly generates stimulus | Describes repeated behaviour |
| Can initialise signals | Can describe clocked or combinational logic |
| Commonly used in testbenches | Used in designs and testbenches |

## Begin and End Blocks

The begin and end keywords group multiple procedural statements.

```verilog
always @(*) begin

    sum = a ^ b;
    carry = a & b;

end
```

Both statements belong to the same procedural block.

This is particularly useful when multiple operations must be performed under the same condition.

## Blocking Assignment

Blocking assignment uses the equals symbol (=).

The current assignment updates its destination before the next procedural statement executes.

### Example

```verilog
always @(*) begin
    a = b;
    c = a;
end
```

Assume:

- a = 5
- b = 10
- c = 0

After execution:

- a = 10
- c = 10

The second statement uses the updated value of a.

Blocking assignments are commonly used for combinational logic.

## Non-Blocking Assignment

Non-blocking assignment uses the symbol (<=).

It evaluates the right-hand expression and schedules the destination update for later in the current simulation time step.

### Example

```verilog
always @(posedge clk) begin
    a <= b;
    c <= a;
end
```

Assume the values before the rising edge are:

- a = 5
- b = 10
- c = 0

After the scheduled updates:

- a = 10
- c = 5

The previous value of a is transferred to c.

This behaviour is useful for modelling multiple flip-flops capturing data at the same clock edge.

## Blocking vs Non-Blocking Assignment

| Blocking | Non-Blocking |
|----------|--------------|
| Uses = | Uses <= |
| Updates before the next statement | Schedules an update |
| Later statements can see the updated value | Later statements can read the previous value |
| Commonly used for combinational logic | Commonly used for sequential logic |

## Understanding Testbench

A testbench is a simulation environment used to verify the behaviour of a design.

The hardware module being verified is called the Design Under Test (DUT).

A basic testbench contains:

- Input stimulus
- Signal declarations
- DUT instantiation
- Timing controls
- Output monitoring
- Expected result checking
- Simulation termination

## Multiplexer Testbench

```verilog
`timescale 1ns/1ps

module mux_2x1_tb;

    reg i0;
    reg i1;
    reg sel;

    wire y;

    mux_2x1 DUT (
        .i0(i0),
        .i1(i1),
        .sel(sel),
        .y(y)
    );

    initial begin

        $monitor("Time=%0t i0=%b i1=%b sel=%b y=%b",
                 $time, i0, i1, sel, y);

        i0 = 0; i1 = 0; sel = 0; #10;
        i0 = 0; i1 = 1; sel = 0; #10;
        i0 = 1; i1 = 0; sel = 0; #10;
        i0 = 1; i1 = 1; sel = 0; #10;

        i0 = 0; i1 = 0; sel = 1; #10;
        i0 = 0; i1 = 1; sel = 1; #10;
        i0 = 1; i1 = 0; sel = 1; #10;
        i0 = 1; i1 = 1; sel = 1; #10;

        $finish;

    end

endmodule
```

## Expected Output

| Time (ns) | i0 | i1 | sel | y |
|-----------|----|----|-----|---|
| 0 | 0 | 0 | 0 | 0 |
| 10 | 0 | 1 | 0 | 0 |
| 20 | 1 | 0 | 0 | 1 |
| 30 | 1 | 1 | 0 | 1 |
| 40 | 0 | 0 | 1 | 0 |
| 50 | 0 | 1 | 1 | 1 |
| 60 | 1 | 0 | 1 | 0 |
| 70 | 1 | 1 | 1 | 1 |

## Understanding Testbench Constructs

| Construct | Function |
|-----------|----------|
| `timescale | Defines simulation time unit and precision |
| #10 | Introduces a simulation delay |
| $display | Displays information when executed |
| $monitor | Displays information when monitored values change |
| $time | Returns simulation time |
| $finish | Terminates simulation |
| DUT | Instance name for the design being verified |

## Thinking from a Verification Perspective

A 2:1 multiplexer contains three independent binary inputs.

Total possible input combinations = 2³ = 8

Therefore, all eight input combinations can be applied to check its binary functionality.

Some questions I considered were:

- Is the correct input selected for each selection value?
- What happens when both inputs are identical?
- What happens when the selection signal changes?
- How does the design behave when an input is unknown?
- How can I automatically compare the actual and expected outputs?

## My Learning Experience

Today's session gave me a better understanding of how Verilog code is organised and how a testbench interacts with a design.

The difference between blocking and non-blocking assignments was particularly interesting because a small change in the assignment operator can change the simulated behaviour.

I also understood that writing a testbench requires thinking about the different situations in which a design may operate.

## Key Takeaways

- Modules describe hardware functionality.
- A testbench verifies the design.
- Initial blocks commonly generate stimulus.
- Always blocks describe repeated behaviour.
- Wire and reg have different modelling purposes.
- Blocking assignments are commonly used for combinational logic.
- Non-blocking assignments are commonly used for sequential logic.
- Verification requires checking different input combinations against expected behaviour.