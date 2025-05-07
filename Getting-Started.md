> **Disclaimer:** OrionPnP is a **work in progress**. While most of the system is functional, some components and documentation are still under development. Use caution when assembling or powering the machine. Refer to the [Changelog](./Changelog) for updates.

---

## Overview

Welcome to **OrionPnP**! This guide will walk you through the basic steps to get up and running with your pick-and-place machine. Whether you're building from scratch or just exploring the project, you're in the right place.

---

## Thinking of Building One?

If you're interested in building your own OrionPnP machine, head over to the [**Build Your Own**](./Build-Your-Own) page for:
- Bill of Materials (BOM)
- 3D models and drawings
- Electronics information
- Assembly guidance

**Note:** While kits may become available in the future once the project gains traction, the OrionPnP is currently DIY-only.

---

## TODO – What This Page Will Include Soon

This page is under construction. Below is a checklist of planned sections and guides that will be added:

### To Be Added:
- [ ] **Hardware Pre-Power Checklist**
  - Visually inspect all solder joints and connectors
  - Verify all power rails with a multimeter (no-load)
  - Ensure stepper drivers are installed correctly and heatsinked
- [ ] **First Power-On Routine**
  - Power up sequence using current-limited bench supply
  - Check for USB/serial connectivity from controller board
  - Verify voltage regulators output expected values
- [ ] **Initial Firmware Upload**
  - Flash Marlin firmware to the mainboard
  - Flash Feeder firmware to feeder boards and host (Only if using feeder expansion board)
- [ ] **Motor/Axis Movement Check**
  - Move each axis a small distance manually
  - Check for mechanical binding or missed steps
- [ ] **Endstop Verification**
  - Manually trigger endstops and check status via serial/host
- [ ] **Feeder Communication Test** (Only if using feeder expansion board)
  - RS485 communication loopback and polling
  - Feed motion & feedback test from serial console
- [ ] **Camera & Lighting Test**
  - Verify USB cameras are recognized by OpenPnP
  - Check LED ring illumination for nozzle and bottom views
- [ ] **Calibration Routines**
  - Nozzle camera alignment
  - Fiducial and part vision tuning in OpenPnP
  - All the calibration from the OpenPnP software

---

## Need Help?

Join the community or check out the [FAQ](./FAQ) for common issues and quick troubleshooting tips.

---

Let us know what you need most, and we’ll prioritize that section.
