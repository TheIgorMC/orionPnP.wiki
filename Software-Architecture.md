Sure, here’s a draft wiki page for documenting the software side of your project, styled to match your existing content:

---

# Software Overview

> **Disclaimer:** This documentation is part of an **ongoing development effort**. The software and protocols described here are functional but subject to active changes and tuning. Hardware and firmware integration is still evolving. Refer to the [[Changelog](https://chatgpt.com/g/g-p-675ffaa29f3481918085ce067d704dd8-progetti-programmazione/c/Changelog)](./Changelog) for the latest changes and compatibility notes.

---

## Overview

This page covers the software architecture, firmware structure, and communication protocol used in the **OrionPnP** system. It includes both the mainboard firmware and the distributed control system for feeders via RS485.

The system is split into two key firmware domains:

* A **custom build of Marlin** running on the mainboard
* Lightweight firmware running on the **feeder and host microcontrollers**

---

## Firmware Structure

### Mainboard (Custom Marlin)

The OrionPnP mainboard runs a **modified version of Marlin**, adapted for pick-and-place operations:


* GPIO hooks to trigger pressure sensor readout

* Controls for solenoids, pump and lights

* No extra features if not needed

Source modifications and build instructions will be documented separately.

### Feeder Firmware

Each feeder has a minimal firmware stack built around:

* RS485-based communication
* An internal state machine to queue and execute feed commands
* Opto-interrupt-based step detection
* Address persistence via EEPROM

Feeder boards use **AVR-based MCUs** with firmware structured for high precision and low-latency responses.

---

## Host Firmware

An intermediate host (or “driver”) may be used to:

* Interface with the feeders over RS485 (multiple lines supported)
* Relay commands from Marlin or OpenPnP
* Handle address assignment and diagnostics
* Optionally display status via OLED and manage a rotary encoder interface

The host typically runs on an **STM32F0/F1 or ATmega32U4-based custom board**, using native USB for PC communication.

---

## Core Features

* Fully asynchronous RS485 protocol with CRC-verified 9-byte packets
* Address assignment via physical programming interface or host-driven broadcast
* Feed motion tracking using optically triggered steps (2mm resolution)
* Multi-command queueing on each feeder
* Visual LED feedback and status monitoring via Neopixel strip
* Optional support for “programming mode” via encoder + screen

---

## In Progress

This section is under active development. The following features and guides are planned:

* [ ] Detailed command list and protocol structure (OrionProtocol.h/.cpp)
* [ ] Host-side address programming flow and schematic
* [ ] SoftwareSerial vs hardware UART tradeoffs for RS485
* [ ] OLED screen modes for host status and programming
* [ ] LED animation library breakdown
* [ ] Integration hooks between feeders and Marlin

---

## Related Pages

* [Hardware Overview](./Hardware-Overview)
* [Build Your Own](./Build-Your-Own)
* [Feeder Architecture](./Feeder-Design)
* [Command Reference](./OrionProtocol)

---

## Feedback

If there’s a particular area you'd like us to prioritize — feeder flashing, debugging, host wiring — let us know.

