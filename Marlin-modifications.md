# Marlin Integration

> **Disclaimer:** OrionPnP is a work in progress. The firmware setup described here is actively evolving and will change as hardware and feature support stabilizes.

---

## Overview

The OrionPnP project uses a custom configuration of the Marlin firmware to manage motion control, toolboard communication, and onboard peripherals such as solenoids, vacuum systems, lights, and pressure sensors. While Marlin is traditionally used for 3D printers, its motion core and modular architecture make it suitable for pick-and-place applications when paired with OpenPnP and custom G-code extensions.

---

## Firmware Base

- **Firmware:** [Marlin 2.1.2.5](https://github.com/MarlinFirmware/Marlin) (**Note:** No updates to Marlin base are expected once we reach stable FW! All updates will be ONLY to the OrionPnP firmware!)
- **Mainboard Target:** STM32F407ZGT6 (custom board will be added later, SKR Pro V1.2 used for development)
- **Interface:** USB serial connection to host PC running OpenPnP
- **Programming:** First programming via J-Link or compatible flasher (as some nRF devkits are). Updates via DFU through USB.

---

## Flashing

To flash this variant of marlin head over to the [releases](https://github.com/TheIgorMC/orionPnP/releases), where you can download the most recent firmware for your machine. Firmware is divided in alpha, beta and public releases. Alpha and beta releases have tags assigned that state this, as in semantic versioning.
Once you have your file, if the board is fresh you will need to use J-Flash to connect to the board. The parameters are as follows:
[WIP]
This is still the recommended way to flash, but a .bin file can be also found in the releases page, to flash with DFU mode enabled.


## Custom Features

The following custom G-code commands were added to support OrionPnP-specific hardware:

### Pressure Sensor Readings

    M10001 ; Read pressure from nozzle 1  
    M10002 ; Read pressure from nozzle 2  

These read values from I²C-connected sensors and report them via serial as float.

### Lighting Control

    M10010 ; Bottom vision light ON  
    M10011 ; Bottom vision light OFF  
    M10012 ; Top vision light ON  
    M10013 ; Top vision light OFF  

Controls for the LED rings for cameras. These assume that LED1 is on the bottom vision, LED2 on the top vision.

### Pump Control

    M10020 ; Turn pump ON  
    M10021 ; Turn pump OFF  

Controls the vacuum pump powering both nozzles.

### Solenoid Control

    M10030 H<n> S<0|1> ; Set solenoid for nozzle <n> (1 or 2)  
      - S1: Vacuum ON  
      - S0: Blowoff ON (disables vacuum first)  

> This ensures mutual exclusivity: activating blowoff will automatically disable vacuum for the same nozzle. A brief delay (~20 ms) is inserted to prevent overlap.

### Solenoid Rest State

    M10031 ; Turn all solenoids OFF  

This command deactivates all solenoids to reduce power draw at the end of a job or during idle time.

---

## Pin Assignments

Pin names such as `PIN_SOL1`, `PIN_SOL2`, etc. are mapped in the board definition (for now in an edited SKR board definition, work is going towards adding an official Core board support.

These pins control:
- Solenoids for vacuum and blowoff
- Lights (top/bottom)
- Pump control
- I²C interfaces for pressure sensors

---

## Usage with OpenPnP

OpenPnP communicates with Marlin over USB, issuing the above M-codes via macro scripts:
- During pick/place actions
- For diagnostics
- In job start/end macros to handle pump and solenoid power management


---

## Next Steps

- Add custom Core board definition
- Wrap all custom gcodes into board definition and/or separate files
- Reorganize Marlin folder (remove unwanted folders to slim down?)
