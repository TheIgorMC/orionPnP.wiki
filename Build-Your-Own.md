# Build Your Own

> **Disclaimer:** OrionPnP is an active development project. The system is functional, but some components, sourcing recommendations, and mechanical tolerances may evolve. Proceed with care and refer to the [Changelog](./Changelog) for updates and hardware revisions.

---

## Overview

Interested in building your own OrionPnP system? This page provides the essential resources to help you get started. While the project is still DIY-only, all major components are designed to be reproducible with commonly available tools and parts.

---

## What's Included

The OrionPnP system is composed of:

- A **custom core machine** built around a modified 3D printer motion platform
- A set of **modular tape feeders**, each addressable and hot-pluggable
- A **mainboard** running a modified version of Marlin
- Optional **host controller** to manage feeders and handle address programming

---

## Bill of Materials (BOM)

### Core Machine

- Frame: V-slot extrusion or Prusa-style motion platform
- Stepper motors: NEMA17
- Motion: GT2 belts, linear rods or rails
- Controller: 32-bit Marlin-compatible board (e.g., SKR series)
- Endstops, limit switches, and Z probes as required

### Feeder Electronics

- Microcontroller: ATmega328PB, ATmega32U4, or STM32F042
- Motor Driver: DRV8833
- Communication: MAX1487 RS485 transceiver
- Sensors: 2x optical interrupters
- Power: 12V input, onboard 3.3V regulation
- Addressable LEDs (WS2812-compatible)

### Host (Optional)

- MCU: STM32F072 or ATmega32U4
- OLED display (SPI, SSD1306 or ILI9341)
- Rotary encoder with push button
- Relay/MOSFET for 12V switching
- Pogo-pin test/programming interface

---

## 3D Models and Drawings

- Feeder frame (STLs for printing)
- Mounting fixtures for rails or front bar
- Programming jig/pogo interface holder
- Cable management clips and PCB covers

All models are parametric and designed in OpenSCAD/Fusion 360 (links coming soon).

---

## Assembly Guidelines

1. **Start with the frame**: Mount rails, belts, motors
2. **Install mainboard**: Flash modified Marlin, configure motion axes
3. **Wire the feeders**: Connect RS485, power, and mount each feeder
4. **Power up the system**: Use current-limited bench supply for initial test
5. **Run feeder self-test**: Check step detection, motor response, and LED feedback
6. **Configure host (optional)**: Connect to USB, verify OLED/encoder

---

## Tools Needed

- Soldering iron and multimeter
- JST or Dupont crimping tool
- USB-TTL adapter (for initial MCU flashing if needed)
- Oscilloscope or logic analyzer (optional for debugging)

---

## Things to Know

- The system is designed to be **modular and serviceable**
- Feeders can be added, removed, or reprogrammed without rebooting the host
- All communication is deterministic, with no auto-discovery unless polled
- No commercial kits are available yet — this is a fully DIY project

---

## Related Pages

- [Software Overview](./Software-Overview)
- [Feeder Design](./Feeder-Design)
- [Command Reference](./OrionProtocol)

---

## Need Help?

If you're building an OrionPnP system and run into problems, feel free to open an issue, reach out on the discussion board, or consult the [FAQ](./FAQ) once published.
