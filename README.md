# SUPER68K REV2

### The Art of 16-bit Computing

*From “READY — Command:” to a Linux workstation serving its own website.*

![Super68K Rev2 motherboard render](Docs/Images/motherboard-render.png)

Super68K Rev2 is my personal homebrew computer project built around the Motorola MC68000. The goal is to create a complete 16-bit computer, from the motherboard and custom chipset to firmware, expansion cards and operating systems.

**Current status:** Motherboard design and PCB routing completed on 24 December 2026. Final sanity checks and PCB review are underway before fabrication. Software runs in a custom emulator, with video experiments tested on real FPGA hardware.

## Hardware

| Component | Specification |
| --- | --- |
| CPU | Motorola MC68000 @ 8 MHz, 16-bit data bus, 24-bit address space |
| Chipset | Two EPM7128S CPLDs: **HYPERION** (system) and **KRONOS** (DRAM) |
| Memory | 1 MiB SRAM + 8 MiB DRAM (72-pin SIMM) |
| Firmware | 1 MiB flash ROM |
| Storage | CompactFlash in True IDE mode |
| Onboard I/O | Dual serial ports, PS/2 keyboard and mouse, battery-backed RTC |
| Expansion | Four 96-pin slots, Super68K Expansion Standard (SES) |
| Diagnostics | POST display, status LEDs, buzzer and ABORT button |
| Power | ATX |
| PCB | Four layers, 1 oz outer copper, 0.5 oz inner copper |

![Completed motherboard PCB routing](Docs/Images/motherboard_full_routed.png)

*Completed motherboard PCB routing — 24 December 2026.*

[View schematics, PCB layers and 3D renders](Docs/PCB_Review).

## What's working

- Custom chipset RTL with simulation and compilation tests.
- MC68000 emulator and interactive workbench with modular expansion cards.
- Boot monitor, CP/M-68K and no-MMU Linux running in the emulator.
- CompactFlash filesystem, platform drivers, RTC and emulated Ethernet.
- Native application SDK, HTTP server and browser-based file manager.
- 80 × 30 VGA text terminal tested on real FPGA hardware via serial hardware-in-the-loop, plus experimental FPGA graphics demos.
- Three-hour emulated Linux endurance test: **15/15 rounds passed**.

![Super68K expansion workbench](Docs/Images/expansion-workbench.png)

The emulated Super68K can even serve its own website. Mission Control displays live system information, while a native file manager provides access to its CompactFlash filesystem.

![Super68K Mission Control](Docs/Images/mission-control-workbench.png)

## Project Timeline

- **4–5 December 2026:** Project started.
- **24 December 2026:** Motherboard design and PCB routing completed.
- **Current stage:** Final sanity checks and PCB review.
- **Next stage:** PCB fabrication and assembly.

## Roadmap

- [x] Motherboard schematic design and PCB routing.
- [ ] Final design review, PCB fabrication and assembly.
- [ ] Physical motherboard bring-up and hardware testing.
- [ ] Boot the ROM monitor, CP/M-68K and Linux on real hardware.
- [ ] Develop dedicated FPGA graphics and Ethernet expansion cards.
- [ ] Develop audio and DMA expansion cards.
- [ ] Explore EmuTOS and MINIX.
- [ ] Develop a custom operating system.

## Credits & Inspiration

Super68K owes a great deal to the homebrew computing and open-source communities. Special thanks to the creators of [Y Ddraig](https://ddraig68k.com/) for the hardware references and inspiration, [Mackerel-68k / Mackerel Linux](https://github.com/crmaykish/mackerel-linux) for the foundation of the Linux port, [ChartreuseK's 68k-Monitor](https://github.com/ChartreuseK/68k-Monitor) for the original monitor, and [Karl Stenerud's Musashi](https://github.com/kstenerud/Musashi) for the CPU emulation core.

Thanks also to Digital Research and the [CP/M archive](https://www.cpm.z80.de/), the [Linux](https://www.kernel.org/) and [BusyBox](https://busybox.net/) communities, and the developers behind KiCad, Quartus, EASy68K, the GNU toolchain and the many other tools and technical resources that make this project possible. The wider retrocomputing community deserves just as much recognition for sharing designs, documentation and experience.

These acknowledgements recognize publicly available work, not personal collaboration, affiliation or endorsement. Third-party work remains subject to its respective licenses.

---

**Designed and developed by Stelios Nikolopoulos.**

This repository serves as a project showcase and development log. The complete development environment is currently maintained locally and will be made publicly available once the physical hardware has been built, tested, and verified to be fully functional.