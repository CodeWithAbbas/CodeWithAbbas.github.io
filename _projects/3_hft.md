---
layout: page
title: HFT Indicators on FPGA
description: Hardware architectures for the MACD, RSI and Aroon indicators on Zynq
img: assets/img/projects/hft_dataflow.png
importance: 3
category: systems
---

High-frequency trading competes on microseconds. To the best of our knowledge,
hardware designs for these three indicators had not been documented in the
literature. We designed architectures for **Aroon, MACD and RSI** on Xilinx Zynq SoC,
with the latency-critical datapaths in programmable logic and everything else in software
on the ARM core.

<figure>
  <img src="/assets/img/projects/hft_dataflow.png" alt="System data flow: Ethernet PHY into the Zynq PS (MAC, ARM, order book) and over AXI into the hardware accelerators in the PL" style="width:100%;background:#fff;border-radius:8px;padding:.5rem">
  <figcaption>Market data enters over Ethernet, the PS parses it and builds the order book, and the indicator accelerators sit in the PL behind AXI-Stream.</figcaption>
</figure>

**The division problem**

MACD required six hardware dividers, and synthesis time had become impractical.
Rather than spend area on them, reformulated the smoothing constants so each
division became a **constant multiply and a right shift**. The shift is free in
hardware, and the multiply maps to DSP blocks. All six MACD dividers were removed.
Pipeline registers then shortened the longest path from 14.0 ns to 7.7 ns. RSI still
needs a true divider, so three divider designs were compared.

<figure>
  <img src="/assets/img/projects/hft_macd_critical_path.png" alt="MACD datapath before and after pipelining: the critical path (red) runs through a multiplier, adder, multiplexer and subtractor, and added registers (blue) break it" style="width:100%;background:#fff;border-radius:8px;padding:.5rem">
  <figcaption>Both designs already use multiply-and-shift. Left: the basic MACD datapath with its critical path in red. Right: added pipeline registers (blue) break that path.</figcaption>
</figure>

**Results**

| | |
|---|---|
| Speed-up over software, best designs | **30×** for MACD, **52×** for RSI |
| MACD and RSI latency | 2.84 µs and 3.22 µs, within **0.38 µs**, so they can run concurrently |
| RSI divider microarchitectures compared | 3, from combinational to fully pipelined |
| Latency techniques | critical-path analysis, pipelining, folding, circuit replication |
| Platform | Xilinx Zynq-7000 SoC (ZedBoard) |

**My role** — lead designer and first author: indicator architectures, the
divider reformulation, critical-path optimization, and the PS-vs-PL comparison.

**Tools** — VHDL, Vivado, ModelSim, MATLAB reference models, C on the ARM core
for the software baseline.

**Links** — [paper (Alexandria Engineering Journal, 2024)](https://doi.org/10.1016/j.aej.2024.03.064) ·
[code: FYP_project](https://github.com/CodeWithAbbas/FYP_project) ·
[diagrams and docs: Academic-Work](https://github.com/CodeWithAbbas/Academic-Work)
