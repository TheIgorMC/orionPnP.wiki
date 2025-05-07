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

- GPIO hooks for pressure sensor integration
- Output control for solenoids, vacuum pump, and lighting
- A minimal footprint — no extra features unless explicitly required

Marlin modifications and build instructions will be documented separately.

### Feeder Firmware

Each feeder runs a small, efficient firmware designed for responsive control and high accuracy. Features include:

- RS485-based communication using a compact 9-byte protocol
- Step-by-step tape advancement with optical sensor feedback
- Internal command queue
- EEPROM-based address persistence

Feeders typically use **AVR-based MCUs**, such as the ATmega328PB or ATmega32U4.

---

## Host Firmware

The optional host (or “driver”) controller coordinates multiple feeders and handles bus communication. It also provides a user interface for address assignment and diagnostics.

Responsibilities:

- Manage up to two RS485 lines for feeders
- Relay commands between Marlin and feeders (or OpenPnP)
- Assign and confirm feeder addresses
- Display status on an OLED screen
- Provide a UI using a rotary encoder

The host is typically based on an **STM32F0/F1** or **ATmega32U4** board with native USB support.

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

- [ ] Full command and packet structure reference (OrionProtocol.h/.cpp)
- [ ] Host-side programming workflow and hardware schematic
- [ ] UART vs SoftwareSerial tradeoffs for host architecture
- [ ] OLED screen modes for host idle, feed, and programming states
- [ ] LED animation utility structure
- [ ] Hooks for host-to-Marlin integration

---

## Related Pages

- [Hardware Details](./Hardware-Details)
- [Build Your Own](./Build-Your-Own)
- [Feeder Design](./Feeder-Design)
- [Command Reference](./OrionProtocol)

---

## Feedback

If there’s a feature or section you'd like us to prioritize — such as host firmware details, feeder debugging, or address assignment flow — let us know.
