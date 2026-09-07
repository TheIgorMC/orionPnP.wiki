# Hardware Details

> **Disclaimer:** This page describes hardware for the OrionPnP project, which is currently a **work in progress**. Specifications and recommendations may change as development continues.

---

## Overview

The OrionPnP is a precision desktop pick-and-place machine designed for DIY assembly, cost-efficiency, and future expandability. Its mechanical design is optimized for reliability and ease of printing and/or sourcing, while its electronics are custom-built to support a scalable, high-performance system.

---

## Specifications

- **Working area:** 300 × 285 mm (with 28 feeders and "full" workplate. Y is reduced to 215mm if using both banks of feeders)
- **Feeder support:** Up to 28 smart feeders per rail, with **two feeder banks supported** (56 total if using 8mm feeders) [Feeder support requires and external host board]
- **Frame:** Built from 2020 aluminum extrusion for rigidity and modding flexibility
- **Drive system:** Belt-driven XY motion with shared Z and rotation per nozzle
- **Motion control:** Powered by Marlin firmware and controlled through OpenPnP
- **Feeder protocol:** Custom protocol for easy use of the feeders, with custom scripts for part detection

---

## Electronics: The Core Board

> *NOTE: for the first validation, a SKR PRO 3D printer board is used instead to reduce cost, while keeping the same MCU*

The heart of the OrionPnP system will be a **custom-designed mainboard** based on the STM32F407ZGT6 microcontroller. Known internally as the **OrionPnP Core Board**, it integrates:
- 6x Built-in **TMC2226 stepper drivers**
- Direct control of solenoids, pumps, and lighting
- Sensors for toolhead pressure monitoring for component pick detection [by default pressure is measured on the manifold, not on the nozzle]
- Sensorless homing support and mechanical endstop compatibility
- Expansion via USB board for modular smart feeders

Details about the board layout, schematics, and firmware integration will be published in the corresponding electronics documentation.

---

## Future Upgrades

The mechanical and electrical design is intentionally modular and forward-compatible with potential upgrades such as:
- Conveyor systems for automated board loading and processing
- Upward- or downward-facing **AOI (Automated Optical Inspection)** cameras
- Paste or glue dispensers

The system is designed to grow with your needs, from prototyping to light production.

---

## Component Sourcing

### Low-Cost, High-Availability

The design emphasizes **cost-efficiency** without sacrificing performance:
- **Most PCB components** are sourced from **JLCPCB / LCSC**, enabling fast and affordable SMT manufacturing
- The system uses **readily available parts** wherever possible to avoid sourcing bottlenecks

### Quality Where It Matters

For mechanical and structural parts, we rely on **trusted AliExpress vendors** known for providing:
- Reliable linear rails and bearings
- Clean-cut belts and pulley systems

Sourcing links and recommended stores will be provided in the BOM and build guide.

---

## 3D Printed Parts

All printable components are:
- Designed for **FDM printing**
- Require **minimal supports** and easy orientation
- Use commonly available materials (ABS, PETG)

Print settings and part orientation guides will be available on the [Build Your Own](./Build-Your-Own) page.

---

More details on mechanical tolerances, fastening hardware, and assembly tips will be added soon.
