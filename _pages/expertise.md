---
layout: page
permalink: /expertise/
title: expertise
description: What I work on, and where I did it.
nav: true
nav_order: 1
---

<div class="xp">
<section class="xp-row" id="hardware-security">
<header><h2>Hardware security</h2><p>Graduate research, ISSF Laboratory</p></header>
<div><ul>
<li>Device authentication from the analog shape of switching signals, below the level that cryptography can check.</li>
<li><b>99.5% real-time accuracy</b> under controlled mounting and 93.6% without it, across eight devices of four hardware types, including same-model pairs.</li>
<li>First author, USENIX VehicleSec &rsquo;26, with <b>all three artifact badges</b>: Available, Functional, and Reproduced.</li>
</ul>
<p class="xp-links"><a href="/projects/1_ids/">Project</a> &middot; <a href="https://www.usenix.org/conference/vehiclesec26/presentation/ali">Paper</a> &middot; <a href="https://zenodo.org/records/19666939">Artifact</a></p></div>
</section>
<section class="xp-row" id="fpga-rtl">
<header><h2>FPGA and RTL design</h2><p>Lead FPGA Engineer, IntelliFPGA, September 2022 to October 2024</p></header>
<div><ul>
<li>Custom AXI-Lite and AXI-Stream IP with DMA, and SoC integration across the PS/PL boundary into DDR on Zynq.</li>
<li>Migration of a legacy Altera codebase to VHDL on Intel <b>Stratix 10 SoC</b>, rebuilding the DMA paths, AXI interfaces, and IP blocks.</li>
<li>Optimized MACD, RSI, and Aroon trading datapaths on Zynq. The six MACD dividers became multiply and shift logic, and pipelining gave a <b>30x MACD speedup</b> over software. First author, Alexandria Engineering Journal, 2024.</li>
<li>Synthesis and timing closure, with verification in ModelSim and Questa.</li>
</ul>
<p class="xp-links"><a href="/projects/3_hft/">Project</a> &middot; <a href="https://doi.org/10.1016/j.aej.2024.03.064">Paper</a> &middot; <a href="https://www.intellifpga.com/about">IntelliFPGA</a></p></div>
</section>
<section class="xp-row" id="validation">
<header><h2>Validation and bring-up</h2><p>IntelliFPGA and graduate research</p></header>
<div><ul>
<li><b>AD9467 ADC and AD9517 clock</b> path brought up end to end: configuration firmware, capture, DDR transfer, and real-time Ethernet.</li>
<li>On-hardware debug with ILA, isolating where silicon and simulation differ.</li>
<li>In the lab, we traced one board at 66.6% live accuracy to parasitic capacitance from the conductive table. Standoffs raised it to <b>98.0%</b>.</li>
<li>Testbenches, Python-generated test vectors, SCPI test automation, logic analyzers, and PicoScope.</li>
</ul>
<p class="xp-links"><a href="https://www.usenix.org/conference/vehiclesec26/presentation/ali">Paper</a> &middot; <a href="/assets/pdf/AbbasAli_CV.pdf">Resume</a></p></div>
</section>
<section class="xp-row" id="ai-hardware">
<header><h2>AI hardware</h2><p>Course project, three-person team, project lead</p></header>
<div><ul>
<li>A 43-class traffic sign CNN from PyTorch to a PYNQ-Z2 board with <b>Vitis HLS and AXI</b> at 100 MHz, using 16-bit fixed-point activations.</li>
<li>95.80% on the full test set in software. On a balanced set of 100 images, <b>hardware matched software on every image</b> (89%).</li>
</ul>
<p class="xp-links"><a href="/projects/4_ml/#cnn-accelerator-on-pynq-z2">CNN accelerator</a></p></div>
</section>
<section class="xp-row" id="signal-systems">
<header><h2>Signal and ADC systems</h2><p>Graduate research, ISSF Laboratory</p></header>
<div><ul>
<li><b>125 MS/s, 14-bit capture</b> on Red Pitaya, with feature extraction and inference on the board.</li>
<li>Capture RTL on Zynq for a 16-bit AD9467 ADC, with DMA into DDR. Second author, IEEE CSR 2025.</li>
<li>Accuracy stayed at <b>99.5% or higher from 40 MSPS up</b> across four board and probe swap tests.</li>
</ul>
<p class="xp-links"><a href="/projects/2_ecu/">Project</a> &middot; <a href="https://doi.org/10.1109/CSR64739.2025.11130113">Paper</a></p></div>
</section>
</div>
<style>.xp-row{display:grid;grid-template-columns:13rem 1fr;gap:.4rem 1.6rem;padding:1rem .9rem;border-top:1px solid var(--global-divider-color);border-left:3px solid transparent;scroll-margin-top:5rem}.xp-row:last-child{border-bottom:1px solid var(--global-divider-color)}.xp-row:target{border-left-color:var(--global-theme-color);background:rgba(128,128,128,.12)}.xp-row h2{font-size:1.1rem;font-weight:600;line-height:1.35;margin:0;color:var(--global-theme-color)}.xp-row header p{font-size:.85rem;line-height:1.4;margin:.25rem 0 0;color:var(--global-text-color-light)}.xp-row ul{margin:0;padding-left:1.1rem}.xp-row li{font-size:.95rem;line-height:1.5;margin:0 0 .25rem}.xp-row .xp-links{font-size:.9rem;margin:.35rem 0 0}@media(max-width:640px){.xp-row{grid-template-columns:1fr;padding:.85rem .7rem}}</style>
