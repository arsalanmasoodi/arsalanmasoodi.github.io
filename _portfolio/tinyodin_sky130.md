---
title: "TinyODIN: Neuromorphic SNN Processor (Sky130 RTL-to-GDS)"
excerpt: "Physical implementation of the tinyODIN spiking neural network processor on SkyWater 130nm, featuring 17 OpenRAM macros, clean DRC/LVS, and interactive 3D layout inspection.<br/><img src='/images/tinyodin/die_photo.jpg' width='500' alt='tinyODIN Die Plot'>"
collection: portfolio
category: academic
layout: custom
tags: [vlsi, asic, openlane, sky130, snn, neuromorphic]
header:
order: 3
date: 31/10/2025
toc: true
toc_sticky: true
classes: wide
---

## 1. Introduction

This project presents the complete RTL-to-GDS physical implementation of **tinyODIN**, an open-source digital neuromorphic processor based on the Leaky Integrate-and-Fire (LIF) neuron model. The implementation targets the **SkyWater 130nm High-Density (`sky130_fd_sc_hd`)** CMOS process using **OpenLane 2** and **OpenROAD**.

The architecture incorporates 17 on-chip SRAM macros generated via OpenRAM: 16 dual-port 2 KB instances for synaptic weight storage and 1 dual-port 1 KB instance for neuron membrane potentials, alongside a central LIF execution unit.

<div style="margin: 24px 0; text-align: center;">
  <img src="/images/tinyodin/die_photo.jpg" style="width: 85%; max-width: 850px; border-radius: 8px; border: 1px solid #334155; box-shadow: 0 4px 20px rgba(0,0,0,0.3);" alt="tinyODIN Annotated Die Plot">
  <p style="font-size: 13px; color: #64748b; margin-top: 8px;"><em>Figure 1: Annotated 3.80 mm × 2.50 mm layout plot showing the central LIF control spine and symmetric OpenRAM synaptic wings.</em></p>
</div>

---

## 2. Interactive 3D Silicon Explorer

The viewer below displays an interactive 3D representation of the layout. You can switch between:
* **Full Die:** Macro floorplan, memory blocks, and power distribution grids across the 3.80 mm × 2.50 mm die.
* **Transistor Cells:** A 35 µm tile cropped from the digital core showing actual polysilicon gates, standard-cell rails, and contact vias.

<div style="width: 100%; height: 580px; border: 1px solid #222530; border-radius: 8px; overflow: hidden; margin: 20px 0; background: #090a0f;">
  <iframe src="/images/tinyodin/chip_3d.html" style="width: 100%; height: 100%; border: none;"></iframe>
</div>

---

## 3. Architecture & Spike Pipeline

The processor processes incoming spikes received over an Address-Event Representation (AER) bus. Each event triggers synaptic weight lookups, updates membrane potentials through a shared time-multiplexed LIF ALU, and emits output spikes when activation thresholds are reached.

```mermaid
flowchart LR
    A[AER Input Bus] --> B[Input Event FIFO]
    B --> C[Synaptic Crossbar Router]
    C --> D[16x 2 KB Synaptic SRAMs]
    D --> E[LIF Arithmetic Logic Unit]
    F[1x 1 KB Neuron State SRAM] <--> E
    E --> G[Spike Output Arbiter]
    G --> H[AER Output Bus]
    I[SPI Config Interface] -. Registers .-> E
```

### 3.1 Memory Subsystem
* **Synaptic Weight Storage:** 16 instances of `sky130_sram_2kbyte_1rw1r_32x512_8` (total 32 KB).
* **Neuron State Storage:** 1 instance of `sky130_sram_1kbyte_1rw1r_32x256_8` (1 KB).
* **Interface:** Dual-port read/write architecture enabling concurrent spike integration and weight updates.

---

## 4. Floorplanning & Macro Placement

With 17 hard memory macros, placement was structured to minimize wirelength and prevent routing congestion in the central arithmetic channel. The floorplan is divided into three functional regions:

* **Left Wing:** 8 synaptic SRAM blocks arranged in two columns of four.
* **Central Channel (Spine):** Digital LIF ALU logic, AER arbiters, SPI configuration registers, and the 1 KB neuron state SRAM.
* **Right Wing:** 8 synaptic SRAM blocks mirrored symmetrically.

| Block / Region | Instances | Dimension (W × H) | Placement Coordinates (X, Y) |
| :--- | :---: | :---: | :--- |
| **Left Synaptic Wing** | 8 | 683.1 × 416.5 µm | Columns at X = 100.0 µm and X = 900.0 µm |
| **Central Neuron SRAM** | 1 | 479.8 × 397.5 µm | X = 1660.0 µm, Y = 1000.0 µm |
| **Digital SNN Spine** | Standard Cells | ~700 × 2340 µm | Center strip (X ≈ 1500 to 2200 µm) |
| **Right Synaptic Wing** | 8 | 683.1 × 416.5 µm | Columns at X = 2220.0 µm and X = 3020.0 µm |
| **Full Die** | — | **3800.0 × 2500.0 µm** | Total area: 9.50 mm² |

---

## 5. Power Distribution Network (PDN)

To ensure voltage drop across the 9.50 mm² die remains under 0.15%, the PDN employs a dual-tier distribution mesh:

* **Metal 4:** Vertical power and ground straps (3.2 µm width, 15 µm pitch) distributing VDD and VSS across macro channels.
* **Metal 5:** Horizontal distribution straps (1.6 µm width) connecting peripheral I/O pads to the internal M4 grid.
* **Macro Guard Rings:** Continuous power rings surrounding each OpenRAM block to isolate sensitive bitcells from switching noise.

---

## 6. Implementation & Signoff Summary

Physical signoff was validated across three timing corners (`nom_tt`, `max_ss`, and `min_ff`):

| Metric | Target | Result | Status |
| :--- | :---: | :---: | :---: |
| **Design Rule Check (DRC)** | 0 violations | **0 violations** | Clean (Magic & KLayout) |
| **Layout vs. Schematic (LVS)** | Netlist match | **Passed** | Netgen Clean |
| **Worst Setup Slack (20 MHz)** | > 0 ns | **+0.56 ns** (max_ss_100C_1v60) | Met |
| **Worst Hold Slack (20 MHz)** | > 0 ns | **+0.116 ns** (min_ff_n40C_1v95) | Met |
| **Total Negative Slack (TNS)** | 0.0 ns | **0.0 ns** | Clean |
| **Worst-Case IR Drop** | < 2.0% | **0.11%** | Met |
| **Antenna Violations** | 0 | 16 pin warnings | Documented |

> **Antenna Note:** 16 pin antenna warnings were identified on long macro interconnect routes. These are non-fatal for test fabrication and can be resolved in a silicon respin through diode insertion (`sky130_fd_sc_hd__diode_2`) on the flagged M3/M4 nets.

---

## 7. Repository & Reproducibility

The complete RTL source, OpenRAM LEF/LIB models, OpenLane configuration scripts, and gzipped layout GDS are available on GitHub:

* **Repository:** [TinyOdin_gds_sky130](https://github.com/arsalanmasoodi/TinyOdin_gds_sky130)
* **Build Flow:** `make build` (OpenLane 2 container)
* **Layout Viewer:** `make view` (KLayout) or `make view-3d` (GDS3D)
