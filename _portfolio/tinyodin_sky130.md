---
title: "TinyODIN: Neuromorphic SNN Processor (Sky130 RTL-to-GDS)"
excerpt: "Physical implementation of the tinyODIN spiking neural network processor on SkyWater 130nm, featuring 17 OpenRAM macros, clean DRC/LVS, and interactive 3D layout inspection.<br/><img src='/images/tinyodin/die_photo.jpg' width='500' alt='tinyODIN Die Plot'>"
collection: portfolio
category: academic
layout: custom
tags: [vlsi, asic, openlane, sky130, snn, neuromorphic]
header:
order: 2
date: 26/11/2024
toc: true
toc_sticky: true
classes: wide
---

## Overview

This project covers the complete RTL-to-GDS physical implementation of **tinyODIN**, an open-source digital neuromorphic processor based on the Leaky Integrate-and-Fire (LIF) neuron model. The target technology is the open-source **SkyWater 130nm High-Density (`sky130_fd_sc_hd`)** CMOS process using **OpenLane 2** and **OpenROAD**.

The design integrates 17 on-chip SRAM macros generated via OpenRAM: 16 dual-port 2&nbsp;KB instances for synaptic weight storage and 1 dual-port 1&nbsp;KB instance for neuron membrane potentials.

<div style="margin: 24px 0; text-align: center;">
  <img src="/images/tinyodin/die_photo.jpg" style="width: 85%; max-width: 850px; border-radius: 8px; border: 1px solid #334155; box-shadow: 0 4px 20px rgba(0,0,0,0.3);" alt="tinyODIN Annotated Die Plot">
  <p style="font-size: 13px; color: #64748b; margin-top: 8px;"><em>Figure 1: Annotated 3.80 mm × 2.50 mm layout plot showing the central LIF control spine and symmetric OpenRAM synaptic wings.</em></p>
</div>

---

## Interactive 3D Silicon Explorer

Below is an interactive WebGL view of the chip layout. You can switch between:
1. **Full Chip Die:** Shows the macro floorplan, SRAM blocks, and power distribution grids across the 3.80&nbsp;mm&nbsp;×&nbsp;2.50&nbsp;mm die.
2. **True Standard Cells (Zoom):** A 35&nbsp;µm tile from the digital core displaying actual polysilicon transistor gates, standard cell power rails, and inter-metal routing vias.

<div style="width: 100%; height: 580px; border: 1px solid #334155; border-radius: 8px; overflow: hidden; margin: 20px 0; background: #07090e;">
  <iframe src="/images/tinyodin/chip_3d.html" style="width: 100%; height: 100%; border: none;"></iframe>
</div>

---

## Architecture & Spike Pipeline

The core processes event-driven spikes received over an Address-Event Representation (AER) bus. Incoming events trigger synapse weight fetches, update membrane potentials via a shared time-multiplexed LIF ALU, and produce output spikes when thresholds are exceeded.

```mermaid
flowchart LR
    A[AER Input Bus] --> B[Input Event FIFO]
    B --> C[Synaptic Crossbar Router]
    C --> D[(16× 2 KB Synaptic SRAMs)]
    D --> E[LIF Arithmetic Logic Unit]
    F[(1× 1 KB Neuron State SRAM)] <--> E
    E --> G[Spike Output Arbiter]
    G --> H[AER Output Bus]
    I[SPI Config Interface] -. Registers .-> E
```

### Memory Subsystem
* **Synaptic Weight Storage:** 16 instances of `sky130_sram_2kbyte_1rw1r_32x512_8` (total 32&nbsp;KB).
* **Neuron State Storage:** 1 instance of `sky130_sram_1kbyte_1rw1r_32x256_8` (1&nbsp;KB).
* **Interface:** Independent read and write ports allowing concurrent spike integration and memory refresh cycles.

---

## Floorplanning & Macro Placement

With 17 hard memory macros, floorplanning requires careful management of routing congestion and power distribution. The floorplan divides the die into three regions:

* **Left Wing:** 8 synaptic SRAM blocks arranged in two columns of four.
* **Central Channel (Spine):** Digital LIF ALU logic, AER arbiters, SPI configuration registers, and the 1&nbsp;KB neuron state SRAM.
* **Right Wing:** 8 synaptic SRAM blocks mirrored symmetrically.

| Block / Region | Instances | Dimension ($W \times H$) | Placement Coordinates $(X, Y)$ |
| :--- | :---: | :---: | :--- |
| **Left Synaptic Wing** | 8 | $683.1 \times 416.5\ \mu\text{m}$ | Columns at $X=100.0\ \mu\text{m}$ and $X=900.0\ \mu\text{m}$ |
| **Central Neuron SRAM** | 1 | $479.8 \times 397.5\ \mu\text{m}$ | $X=1660.0\ \mu\text{m},\ Y=1000.0\ \mu\text{m}$ |
| **Digital SNN Spine** | Standard Cells | $\sim 700 \times 2340\ \mu\text{m}$ | Center strip ($X \approx 1500$ to $2200\ \mu\text{m}$) |
| **Right Synaptic Wing** | 8 | $683.1 \times 416.5\ \mu\text{m}$ | Columns at $X=2220.0\ \mu\text{m}$ and $X=3020.0\ \mu\text{m}$ |
| **Full Die** | — | **$3800.0 \times 2500.0\ \mu\text{m}$** | Total area: $9.50\ \text{mm}^2$ |

---

## Power Distribution Network (PDN)

To keep IR drop across the 9.50&nbsp;mm² area below 0.15%, the PDN uses a two-tier mesh:
* **Metal 4:** Vertical power and ground straps ($3.2\ \mu\text{m}$ width, $15\ \mu\text{m}$ pitch) carrying $V_{DD}$ and $V_{SS}$ across macro boundaries.
* **Metal 5:** Horizontal top-level distribution straps ($1.6\ \mu\text{m}$ width) linking peripheral power pads to the M4 grid.
* **Macro Rings:** Dedicated standard-cell power rings around each OpenRAM macro boundary.

---

## Implementation & Signoff Summary

Physical signoff was carried out across 3 process corners (`nom_tt`, `max_ss`, and `min_ff`):

| Metric | Target | Result | Status |
| :--- | :---: | :---: | :---: |
| **Design Rule Check (DRC)** | 0 violations | **0 violations** | Clean (Magic & KLayout) |
| **Layout vs. Schematic (LVS)** | Netlist match | **Passed** | Netgen Clean |
| **Worst Setup Slack (20 MHz)** | $> 0\ \text{ns}$ | **$+0.56\ \text{ns}$** (`max_ss_100C_1v60`) | Met |
| **Worst Hold Slack (20 MHz)** | $> 0\ \text{ns}$ | **$+0.116\ \text{ns}$** (`min_ff_n40C_1v95`) | Met |
| **Total Negative Slack (TNS)** | $0.0\ \text{ns}$ | **$0.0\ \text{ns}$** | Clean |
| **Worst-Case IR Drop** | $< 2.0\%$ | **$0.11\%$** | Met |
| **Antenna Violations** | 0 | 16 minor pin warnings | Documented |

> **Antenna Note:** 16 pin antenna warnings remain on long macro interconnect routes. These are non-fatal for test tapeout and can be resolved in a second revision using diode insertion (`sky130_fd_sc_hd__diode_2`) on the affected M3/M4 nets.

---

## Repository & Reproducibility

The full design files, Verilog RTL, OpenRAM macro models, OpenLane configurations, and gzipped GDS are public on GitHub:

* **Repository:** [TinyOdin_gds_sky130](https://github.com/arsalanmasoodi/TinyOdin_gds_sky130)
* **Build Flow:** `make build` (OpenLane 2 container)
* **Layout Viewer:** `make view` (KLayout) or `make view-3d` (GDS3D)
