# Build Your Own

> **Disclaimer:** OrionPnP is an active development project. The system is functional, but some components, sourcing recommendations, and mechanical tolerances may evolve. Proceed with care and refer to the [Changelog](./Changelog) for updates and hardware revisions.

---

## Overview

Interested in building your own OrionPnP system? This page provides the essential resources to help you get started. While the project is still DIY-only, all major components are designed to be reproducible with commonly available tools and parts.

---

## What's Included

The OrionPnP system is composed of:

- A **custom core machine** built around a custom motion platform
- A **mainboard** running a modified version of Marlin
- A set of **modular tape feeders**, each addressable and hot-pluggable
- Optional **host controller** to manage feeders and handle address programming

---

## Bill of Materials (BOM)

An always updated copy of the BOM can be downloaded by going on the CAD page [here](https://github.com/TheIgorMC/orionPnP/blob/main/CAD)
A readme will also be added with the current BOM once finalized enough (i.e. after the manual is written).

---

## 3D Models and Drawings

The entire CAD model is made in Fusion360, but the file is too big to upload here. The printable files, BOM and build guide will also be uploaded to [my printables account](https://www.printables.com/@TheIgorMC) once all the files will be good enough for printing.
The repo's CAD folder with all the prepared files so far can be found [here](https://github.com/TheIgorMC/orionPnP/tree/main/CAD) and will be slowly populated with all the information needed.

---
## 3D printing parts

Parts are made to be the least support-intensive possible, while making them as printable as possible.
Overhangs are reduced to a minimum and holes are made in a way that needs no support (if printed at 0.3mm layer height or less).
Heatset inserts are needed and their entrance where possible has a chamfer to ease insertion.
Side printed holes have a "teardrop" shape where possible to reduce issues during printing. This is not enforced in design so it will depend on the pieces and how critical they are.

---

## Assembly Guidelines

> !!! THE MANUAL IS NOT YET COMPLETE !!!

The manual is in active development, you will find it in the home folder of the repository. As of now we are in R01 (revision 1) and versioning is going on for tracking updates. 

---

## Tools Needed

- Basic tools (screwdrivers, pliers, wrench...). Ball head hex drivers are recommended as some screws will be hard to reach otherwise!
- Soldering iron and multimeter
- JST or Dupont crimping tool for harness crimping. If you are not used to it, get extra terminals and get confident before starting this project!
- J-Link or compatible tool (like nRF devkits) for flashing the motherboard and the feeder host
- USBAsp or compatible ICSP programmer for the Feeders' ATMega. You might have to make an adapter for programming, work is ongoing for a simple adapter PCB to ensure ease of use

---

## Things to Know

- The system is designed to be **modular and serviceable**
- Feeders can be added, removed, or reprogrammed without rebooting the host (ideally, at least)
- All communication is deterministic, with no auto-discovery unless polled
- No commercial kits are available yet — this is a fully DIY project. Kits **may** come in the future, if demand is high enough

---

## Related Pages

- [Software Overview](./Software-Overview)
- [Feeder Design](./Feeder-Design)
- [Command Reference](./OrionProtocol)

---

## Need Help?

If you're building an OrionPnP system and run into problems, feel free to open an issue, reach out on the discussion board, or consult the [FAQ](./FAQ) once published.
