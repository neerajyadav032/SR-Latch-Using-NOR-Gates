# SR Latch Using NOR Gates (Verilog HDL)

## Overview

This project implements an SR (Set-Reset) Latch using cross-coupled NOR gates in Verilog HDL. The SR latch is a fundamental sequential logic circuit capable of storing one bit of information.

## Features

* Verilog HDL implementation
* Cross-coupled NOR gate realization
* Functional simulation testbench
* Verification of Set, Reset, Hold, and Invalid states
* Compatible with Xilinx Vivado

## Circuit Description

The SR latch consists of two NOR gates connected in a feedback configuration.

### Logic Equations

Q = ~(R | Qbar)

Qbar = ~(S | Q)

### Truth Table

| S | R | Q(next) | Qbar(next) | Operation     |
| - | - | ------- | ---------- | ------------- |
| 0 | 0 | Hold    | Hold       | Memory State  |
| 1 | 0 | 1       | 0          | Set           |
| 0 | 1 | 0       | 1          | Reset         |
| 1 | 1 | 0       | 0          | Invalid State |

### Input Characteristics

For a NOR-based SR latch, the inputs are **active HIGH**:

* S = 1 → Set
* R = 1 → Reset
* S = 0 and R = 0 → Hold
* S = 1 and R = 1 → Invalid

## Project Files

```text
├── sr_latch_nor.v
├── sr_latch_nor_tb.v
├── screenshots/
│   ├── waveform.png
│   └── rtl_schematic.png
└── README.md
```

## Simulation

The testbench applies different input combinations to verify:

* Set operation
* Hold operation
* Reset operation
* Invalid state condition

## Tools Used

* Verilog HDL
* Xilinx Vivado
* GitHub

## Learning Outcomes

* Sequential circuit design
* NOR gate latch implementation
* Feedback-based memory circuits
* Verilog HDL coding and simulation
* Digital logic verification

## Author

Neeraj Yadav

M.Tech (Research)

IIT Dharwad
