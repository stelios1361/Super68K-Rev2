# SUPER68K REV2

### The art of 16-bit computing

*From “READY — Command:” to a Linux workstation serving its own website.*

![Super68K Rev2 motherboard render](Docs/Images/motherboard-render.png)

Super68K Rev2 is my homebrew computer built around the Motorola MC68000. The aim is to build a complete computer from the ground up: motherboard, chipset, firmware, expansion bus, operating systems and peripheral hardware.

The project combines classic 16-bit computing with modern development tools. A custom emulator allows me to develop and test software before the motherboard is manufactured, while real FPGA hardware is used to experiment with video output and serial communication.

## Hardware specifications

| Component | Specification |
| --- | --- |
| Processor | Motorola MC68000, 8 MHz |
| Architecture | 16-bit data bus, 24-bit address space |
| Chipset | Two Altera EPM7128S CPLDs: **HYPERION** (system controller) and **KRONOS** (DRAM controller) |
| Memory | 1 MiB SRAM + 8 MiB DRAM (72-pin SIMM) |
| Firmware | 1 MiB flash ROM |
| Storage | CompactFlash, True IDE mode |
| Serial | MC68681 DUART, two serial ports |
| Keyboard and mouse | PS/2, VT82C42 controller |
| Real-time clock | DS3234, battery backed |
| Expansion | Four 96-pin slots, custom Super68K Expansion Standard (SES) |
| Diagnostics | Two-digit POST display, status LEDs, buzzer and ABORT button |
| Power | ATX power supply |

## Current development status

The Rev2 motherboard is designed in KiCad and PCB routing is in progress. It has not yet been manufactured or tested as a complete physical computer.

- Custom HYPERION and KRONOS chipset logic, with simulation and compilation work completed to date.
- Custom MC68000 emulator/workbench with memory, peripherals and modular expansion-card emulation.
- Boot monitor and CP/M-68K port running in the emulator.
- Linux port with CompactFlash storage, platform drivers, RTC and emulated Ethernet support.
- Native application development tools and a working HTTP server/file manager.
- FPGA-based VGA text terminal (80 columns × 30 rows), tested on real FPGA hardware through the serial hardware-in-the-loop interface.
- Experimental FPGA graphics accelerator and rendering demos.
- A three-hour Linux endurance test in the emulator completed all 15 test rounds successfully.

![Motherboard PCB layout in progress](Docs/Images/motherboard-layout.png)

## Software and the virtual machine

The Super68K workbench emulates the motherboard and its expansion cards, allowing firmware, operating systems and native applications to be developed while the physical board is being completed.

![Super68K expansion workbench](Docs/Images/expansion-workbench.png)

The emulated machine can even serve its own website. Mission Control displays live system information, while a native file manager allows files to be uploaded to and downloaded from its CompactFlash filesystem.

![Super68K Mission Control](Docs/Images/mission-control-workbench.png)

## Roadmap

- [ ] Finish motherboard routing and electrical checks.
- [ ] Manufacture and assemble the first Rev2 motherboard.
- [ ] Bring up the CPU, chipset, memory and onboard peripherals on real hardware.
- [ ] Boot the monitor, CP/M-68K and Linux on the physical machine.
- [ ] Develop dedicated FPGA graphics and Ethernet expansion cards.
- [ ] Explore additional operating systems, including EmuTOS and MINIX.
- [ ] Develop a custom operating system for Super68K.

## About this repository

This is a public showcase and development log. The complete development environment, source projects and working disk images are maintained locally and are not distributed here.

Designed and developed by **Stelios Nikolopoulos**.
