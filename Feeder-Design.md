# Feeder Design

> **Disclaimer:** This hardware design is part of an ongoing project. It is functional but still under refinement. Electrical characteristics and mechanical tolerances are subject to change as testing progresses.

---

## Overview

Each OrionPnP feeder is a self-contained, addressable module capable of tape feeding and peeling operations. Communication is handled via a shared RS485 bus, and each feeder responds to commands from the host using a simple protocol (see [Command Reference](./OrionProtocol)).

The feeder is designed for modularity, hot-swappability, and precise control using minimal wiring.

---

## Electrical Design

### MCU

- **ATMEGA328PB**
  - 5V Logic
  - UART for RS485 communication + extra UART1 for debug
  - EEPROM used for address storage
  - ICSP interface for programming via custom header

### Motors

- **2 DC Motors*
  - Motor A: **Feed**
  - Motor B: **Peel**
- Driven via **DRV8833 H-Bridge**
  - Supports PWM for speed control
  - Supports braking for precise stop

### Sensor

- **AS5600 Rotary encoder**
  - Precise measurement of the sprocket wheel's posiiton
  - Enable high-precision step detection
  - Independent of tape material/color

### Communication

- **RS485** using **MAX1487** transceiver
  - Bus-based protocol
  - Shared DE/RE control pin
  - Fully supported from 5V logic on the ATMega

### Power

- 12V input (shared across feeders)
- Onboard regulator for MCU and motor driver

### Addressing

- Address assigned via host automatically
- Address is volatile, allows swaps without worrying about addressing
- Information on installed tape (pitch, etc) saved in EEPROM

---

## Mechanical Features

- Compact 1.2mm thick PCB with mounting holes
- Pogo-pin interface for:
  - Power
  - RS485 bus
  - Programming port
- Integrated debug/status LED (Neopixel-compatible)

---

## Programming Header / Interface

Each feeder has a custom programming strip in the shape of a 1x6 2.54mm pitch header left unpopulated.
Programming is done by keeping pressure on that header. Pinout is:
1. MISO
2. 5V
3. CLK
4. MOSI
5. RESET
6. GND

---

## LED Feedback

Each feeder has 1 onboard RGB LED:
- Status indication (idle, active, error)
- Glow or blink animations during communication or testing

Animations are handled asynchronously by a dedicated utility library.

---

## Firmware Features

See [Software Overview](./Software-Overview) for full details. Key behaviors include:
- Command queueing
- Step-by-step tape advancement
- Non-blocking LED feedback and command parsing
- Reliable communication using CRC-validated packets

---

## Planned Enhancements

- Fault pin support (from DRV8833)
- USB-based self-test / configuration

---

## Related Pages

- [Software Overview](./Software-Overview)
- [Command Reference](./OrionProtocol)
- [Build Your Own](./Build-Your-Own)
