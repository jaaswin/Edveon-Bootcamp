# Session 03 – Self-Learning and Individual HR Interaction

## Overview

During this session, I spent some time revisiting the concepts discussed in the CEO and Verilog sessions.

We also had an individual interaction with the HR team, where each participant was given an opportunity to share their experience of the first week of the bootcamp and provide feedback.

This session gave me an opportunity to reflect on my learning progress, the challenges I faced and the areas where I need to improve.

## Self-Learning Session

My main focus during self-learning was to strengthen my understanding of chip architecture, instruction execution and Verilog fundamentals.

Instead of simply going through the definitions again, I tried to understand how the concepts were connected.

## Topics Revisited

- Chip architecture
- Responsibilities of a Chip Architect
- Computer architecture
- Instruction execution
- Multiplication using shift operations
- Verilog module structure
- Module instantiation
- Testbench development
- Blocking and non-blocking assignments
- Timing diagrams
- Data Valid Protocol

## Understanding the Relationship Between Architecture and RTL

One of the concepts I reflected on was how an architectural decision eventually becomes a hardware implementation.

Consider the requirement of designing a hardware system that performs addition.

### Architecture Level

The architect determines:

- Number of input operands
- Input and output widths
- Required performance
- Storage requirements
- Processing resources
- Communication interfaces

### RTL Design Level

The RTL engineer describes the required functionality using a Hardware Description Language.

### Verification Level

The verification engineer checks whether the implemented design satisfies the specification.

### Physical Implementation Level

The design is converted into a physical layout that can be manufactured.

This helped me connect chip architecture with the different VLSI domains discussed during the previous session.

## Revisiting Verilog Fundamentals

I spent time understanding the purpose of each part of a Verilog program.

| Concept | My Understanding |
|---------|------------------|
| Module | Defines a hardware component |
| Input | Receives information |
| Output | Provides the result |
| Wire | Connects driven signals |
| Reg | Holds a procedurally assigned value |
| Assign | Describes continuous behaviour |
| Always | Describes repeated procedural behaviour |
| Initial | Starts a procedural block once |
| Instantiation | Creates an instance of a module |
| Testbench | Provides an environment to verify a design |

## Developing a Verification Mindset

While revisiting the multiplexer example, I started thinking about how to approach a design from a verification perspective.

For every circuit, I should first understand:

- What is the expected functionality?
- What are the input and output signals?
- How many possible input combinations exist?
- Are there any control signals?
- Is the design combinational or sequential?
- What happens during reset?
- Is there any latency?
- What conditions could cause unexpected behaviour?

These questions help me plan test scenarios before writing a testbench.

## Individual HR Interaction

During the session, the HR team interacted with each participant individually to understand how the first week of the bootcamp had been.

We were given an opportunity to share our experiences and feedback.

I appreciated this interaction because it gave me a chance to reflect on my progress and understand how I had adapted to the bootcamp environment.

## Reflection on My First Week

During the first week, I had the opportunity to explore several technical and non-technical areas.

### Technical Learning

- VLSI industry overview
- Chip manufacturing
- Analog and digital circuits
- Continuous and discrete signals
- Digitalization
- Sampling, quantization and encoding
- Processing and storage
- Transistor fundamentals
- FPGA architecture
- Look-Up Tables
- Verilog programming
- Waveform analysis
- Data Valid Protocol
- Chip architecture

### Personal Development

- Communication skills
- Teamwork
- Self-awareness
- Active listening
- Attention and concentration
- Asking technical questions
- Receiving individual feedback
- Expressing my understanding
- Independent learning

## Changes in My Learning Approach

One improvement I want to continue developing is the habit of asking questions while learning.

Previously, I often focused on understanding the definition and working principle of a concept.

During this bootcamp, I have started thinking about additional questions.

- Why was this concept introduced?
- What problem does it solve?
- Can the same functionality be achieved differently?
- What happens if a particular component is removed?
- What are its practical limitations?
- How can its functionality be verified?

This approach has encouraged me to explore topics more deeply.

## Areas Where I Want to Improve

### Technical Knowledge

I want to strengthen my understanding of digital electronics, Verilog and computer architecture.

### Coding Practice

I want to become more comfortable writing design modules and testbenches independently.

### Logical Thinking

I want to improve my ability to analyse different scenarios and predict the behaviour of digital circuits.

### Technical Communication

I want to explain concepts using simple language and appropriate technical terminology.

### Waveform Analysis

I want to practise reading timing diagrams and identifying unexpected signal behaviour.

### Confidence

I want to participate more actively in technical discussions and ask questions whenever I have doubts.

## My Goals for the Upcoming Week

| Area | Goal |
|------|------|
| Verilog | Write modules independently |
| Verification | Develop testbenches and test scenarios |
| Digital Electronics | Strengthen fundamental concepts |
| Waveforms | Analyse signals clock cycle by clock cycle |
| Communication | Explain technical concepts clearly |
| Interaction | Participate actively in discussions |
| Documentation | Maintain daily learning updates on GitHub |
| Feedback | Apply suggestions received during assessments |

## My Learning Experience

The individual HR interaction gave me an opportunity to think about how much I had learnt during the first week.

I particularly appreciate the combination of technical sessions, self-learning, doubt-clearing discussions, assessments and interactive HR activities.

Each of these sessions has helped me identify different areas for improvement.

I want to use the upcoming week to apply what I have learnt, improve my practical skills and become more independent in approaching technical problems.