# Software Overview

> **Disclaimer:** OrionPnP is a work in progress. This software documentation reflects the current state of development and may change as the system evolves. Features, implementation details, and firmware behavior are subject to revision. See the [Changelog](./Changelog) for recent updates.

---

## Overview

This page outlines the software architecture and firmware components that drive the OrionPnP system. It includes details on the custom mainboard firmware, communication protocol, and the distributed logic running on individual feeders and the host interface.

The software stack is split into two main domains:

- A **custom Marlin build** running on the machine’s mainboard
- Lightweight firmware running on the **feeder and host microcontrollers**

---

## Firmware Structure

### Mainboard (Custom Marlin Build)

The OrionPnP mainboard uses a modified version of Marlin, adapted specifically for pick-and-place operation. Key additions include:

- Custom GCODE integration for retrieving crucial parameters
- Output control for solenoids, vacuum pump, and lighting
- A minimal footprint — no extra features unless explicitly required

For flashing instructions refer to [Marlin Modifications](.\Marlin-modifications)

### Feeder Firmware

Each feeder runs a small, efficient firmware designed for responsive control and high accuracy. Features include:

- RS485-based communication using a compact 9-byte protocol
- Step-by-step tape advancement with optical sensor feedback
- Internal command queue
- EEPROM-based address persistence

Feeders' MCU of choice was the ATmega328PB for its good performance, low cost and 5V compatible logic levels.

---

## Host Firmware

The optional host (or “driver”) controller coordinates multiple feeders and handles bus communication. It also provides a user interface for address assignment and diagnostics.

Responsibilities:

- Manage up to two RS485 lines for feeders + a dedicated line for programming
- Relay commands between feeders and OpenPnP
- Assign and confirm feeder addresses
- Display status on an OLED screen
- Provide a UI on the screen, navigable using a rotary encoder

The host board rocks an STM32F072R8T6 MCU, chosen for the abundance of Serials and native USB integration.

---

## Core Features

- Asynchronous RS485 protocol with CRC-verified, fixed-size packets
- Hot-pluggable address assignment with physical programming interface
- 2mm-resolution feed control via alternating opto-interrupters
- Local command queue for each feeder (buffered execution)
- LED feedback with configurable animations (idle, error, activity)
- OLED-based UI for host status and address programming

---

## In Progress

The software continues to evolve. The following features are planned for inclusion or documentation:

- [x] Full command and packet structure reference (OrionProtocol.h/.cpp)
- [ ] Host-side programming workflow and hardware schematic
- [ ] OLED screen modes for host idle, feed, and programming states

---

## Related Pages

- [Hardware Details](./Hardware-Details)
- [Build Your Own](./Build-Your-Own)
- [Feeder Design](./Feeder-Design)
- [Command Reference](./OrionProtocol)

---

## Feedback

If there’s a feature or section you'd like us to prioritize — such as host firmware details, feeder debugging, or address assignment flow — let us know.
