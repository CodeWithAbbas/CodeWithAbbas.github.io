---
layout: page
title: Hardware Design Projects
description: A 16-bit CPU and a CNN accelerator on Zynq
img: assets/img/projects/cpu_waveform.png
importance: 4
category: systems
---

**My role** — team coursework. The CPU was done with one teammate. The CNN accelerator
was done with two teammates, and I was the project lead.

#### 16-bit single-cycle CPU in VHDL

Full datapath on Zynq-7020 — ALU with eight operations, 8×16-bit dual-read register
file, 16-entry instruction memory, program counter and control unit, with R-type and
I-type instruction formats. Functionally verified in simulation and timing-closed.

<figure>
  <img src="/assets/img/projects/cpu_waveform.png" alt="Vivado behavioral simulation of the CPU: clock, program counter, fetched instruction, decoded opcode and register addresses, ALU result and register-file contents" style="width:100%;border-radius:8px">
  <figcaption>Behavioral simulation: instruction fetch, decode fields, control signals and ALU result across the first seven instructions.</figcaption>
</figure>

| Synthesis on Zynq-7020 (xc7z020) | |
|---|---|
| LUTs | 207 / 53,200 (0.39%) |
| Flip-flops | 135 / 106,400 (0.13%) |
| I/O | 18 / 200 |
| Maximum clock frequency | **143.0 MHz** |
| Worst negative slack | +0.114 ns |
| Worst hold slack | +0.355 ns |

**Tools** — VHDL, Vivado synthesis and implementation, behavioral simulation.
[code](https://github.com/CodeWithAbbas/Comp_Arch_Project) *(ECE 575)*

#### CNN accelerator on PYNQ-Z2

We trained a 43-class traffic sign CNN in PyTorch (**95.80%** on the GTSRB test set), built
the accelerator in Vitis HLS, and deployed it on the board over AXI at 100 MHz. Activations
are 16-bit fixed point. Weights are floating point and stay in DDR. On a balanced set of
100 images, **hardware matched software on every image**, with 89% accuracy. The full
system uses 62% of the LUTs.
**Tools** — PyTorch, Vitis HLS, Vivado, PYNQ. *(ECE 554)*

---

Related journal work compares machine learning models for financial time-series
prediction, published in [*PLOS ONE* (2023)](https://doi.org/10.1371/journal.pone.0286362).
