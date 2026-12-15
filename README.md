# Hybrid MTC NAND Gate and 2×1 Multiplexer Design

## Introduction

Digital circuits are built using basic logic gates such as AND, OR and NOT. Among these, the NAND gate is particularly important because it is a universal gate, meaning that other basic logic functions can be constructed using NAND gates.

As electronic devices become smaller and faster, designing circuits that consume less power while providing high operating speed becomes increasingly important.

This project explores a hybrid NAND gate architecture called the **MTC NAND Gate**, which combines three different logic techniques: MOS Current Mode Logic (MCML), Transmission Gate Logic (TGL), and Complementary Pass Transistor Logic (CPTL).

The proposed architecture is studied at 45 nm and 180 nm technology nodes. Its application is also demonstrated through the design of a 2×1 multiplexer.

## Why a Hybrid NAND Gate?

Different logic design techniques have different advantages and limitations.

- **MCML:** Provides high-speed switching using current steering and small voltage swings, but has static power consumption.
- **Transmission Gate Logic (TGL):** Uses transmission gates to select signal paths efficiently.
- **Complementary Pass Transistor Logic (CPTL):** Uses fewer transistors for implementing logic functions, helping reduce circuit complexity and input capacitance.

Instead of relying on a single logic family, the proposed architecture combines these techniques so that the strengths of one approach can compensate for the limitations of another.

## Proposed MTC NAND Gate Architecture

The proposed circuit is organized into three main stages.

### 1. Input Stage – CPTL and Transmission Gates

The input stage uses CPTL-based inverters to generate complementary input signals.

These signals are provided to a transmission gate multiplexer (TG-MUX), which selects the appropriate signal path according to the input conditions.

### 2. Core Stage – MOS Current Mode Logic

The selected signals are processed by an MCML core consisting of an NMOS differential pair, PMOS active loads and a constant current source.

The differential pair steers current between two branches depending on the input combination. This enables high-speed operation with relatively small internal voltage swings.

### 3. Output Stage – CMOS Inverter Buffers

The MCML core produces differential signals with relatively low voltage swings.

CMOS inverter buffers are used at the output to restore full logic voltage levels and provide the required output drive strength.

Together, these three stages form the proposed hybrid MTC NAND gate.

## Working Principle

A NAND gate produces a LOW output only when both its inputs are HIGH. For all other input combinations, its output is HIGH.

| Input A | Input B | NAND Output |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

The proposed circuit uses the transmission gate stage to select the appropriate signal path. The MCML differential core then steers the current according to the input combination, and the output buffers restore the final logic level.

This combination allows the circuit to perform the NAND operation using a hybrid logic architecture.

## 2×1 Multiplexer Implementation

A multiplexer (MUX) is a digital circuit that selects one input from multiple available inputs and forwards it to a single output.

A 2×1 multiplexer has:
- Two data inputs: D0 and D1
- One select input: S
- One output: Y

Its operation is simple:

- When S = 0, the output follows D0.
- When S = 1, the output follows D1.

In this project, the proposed hybrid MTC NAND gate is used to construct a 2×1 multiplexer. The implementation consists of three hybrid MTC NAND gates and one CMOS OR gate.

This demonstrates how the proposed NAND architecture can be applied beyond an individual logic gate to build a higher-level combinational circuit.

## Simulation and Performance Analysis

The proposed NAND gate is evaluated at two technology nodes:

- 45 nm
- 180 nm

The research uses HSPICE simulation to study circuit behavior and evaluate its performance.

The following parameters are considered:

**1. Dynamic Power:** Measures the power consumed during circuit switching.

**2. Propagation Delay:** Measures the time taken for a change in input to produce a corresponding change in output.

**3. Power Delay Product (PDP):** Represents the product of power consumption and propagation delay. It is used to evaluate the trade-off between power and speed.

**4. Energy Delay Product (EDP):** Combines energy consumption and delay to evaluate energy efficiency.

Transient simulation waveforms are used to verify the NAND gate's logical operation at both technology nodes.

Monte Carlo analysis is also performed using 500 iterations to examine variations in circuit performance due to process fluctuations.

The 2×1 multiplexer is evaluated separately through transient simulation and performance measurements.

## Design Figures

The repository contains the following circuit diagrams and simulation results:

- Proposed MTC NAND gate block diagram
- Transistor-level MTC NAND gate schematic
- 45 nm transient simulation waveform
- 180 nm transient simulation waveform
- Monte Carlo statistical analysis
- 2×1 multiplexer transistor-level schematic



