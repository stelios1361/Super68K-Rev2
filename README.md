# SUPER68K REV2

### The Art of 16-bit Computing

![Super68K Rev2 motherboard render](Docs/Images/motherboard-render.png)

Super68K Rev2 is a complete 16-bit homebrew computer designed around the Motorola MC68000. I am designing the whole system: the motherboard, the custom chipset, the firmware, the expansion cards and the software that runs on it.

**Current status:** The motherboard design was completed and reviewed on 27 December 2026. PCB fabrication is next. Until the board is built, the software runs in a custom emulator, and the video experiments run on real FPGA hardware.

## Documentation

- **[Hardware Reference (PDF)](Docs/Reference/Super68K_Rev2_Hardware_Reference.pdf):** architecture, memory map, registers, expansion slots, pin tables, parts list and schematic.
- **[Schematic (PDF)](Docs/PCB_Review/Schematic.pdf)**
- **[PCB layers and 3D render](Docs/PCB_Review)**

## Hardware

| Component | Specification |
| --- | --- |
| CPU | Motorola MC68000 at 8 MHz, 16-bit data bus, 24-bit address space |
| Chipset | Two EPM7128S CPLDs: **HYPERION** (system controller) and **KRONOS** (DRAM controller) |
| Memory | 1 MiB SRAM and 8 MiB DRAM on a 72-pin SIMM |
| Firmware | 1 MiB flash ROM |
| Storage | CompactFlash in True IDE mode |
| Onboard I/O | Two serial ports, PS/2 keyboard and mouse, battery-backed real-time clock |
| Expansion | Four 96-pin slots using the Super68K Expansion Standard (SES), one of them DMA-capable |
| Diagnostics | POST display, status LEDs, buzzer and ABORT button |
| Power | ATX supply with soft power switch |
| PCB | 347 × 195 mm, four layers, 1 oz outer and 0.5 oz inner copper |

![Super68K Rev2 PCB routing](Docs/Images/motherboard_full_routed.png)

*Final PCB routing, December 2026.*

## Software and emulation

The emulator models the motherboard and its expansion cards, so firmware and operating systems can be developed before the hardware exists.

- **Firmware:** boot monitor with power-on diagnostics.
- **Operating systems:** CP/M-68K and no-MMU Linux, both running in the emulator.
- **Linux support:** CompactFlash filesystem, platform drivers, real-time clock and emulated Ethernet.
- **Applications:** native SDK, HTTP server and browser-based file manager.
- **Endurance:** a three-hour emulated Linux test passed all 15 rounds.

![Super68K expansion workbench](Docs/Images/expansion-workbench.png)

*The emulator workbench with its modular expansion cards.*

The emulated Super68K can even serve its own website. Mission Control shows live system information, and the file manager gives access to the CompactFlash card from a browser.

![Super68K Mission Control](Docs/Images/mission-control-workbench.png)

*Mission Control, served by the emulated machine.*

## Chipset and FPGA work

- HYPERION and KRONOS are written in Verilog and tested in simulation, including bus timing with the delays of the final PCB layout.
- An 80 × 30 VGA text terminal runs on real FPGA hardware, connected to the emulator over a serial link.
- Experimental FPGA graphics demos are the first step towards a dedicated graphics card.

## Roadmap

- [x] Motherboard schematic and PCB layout
- [x] Design review and simulation
- [ ] PCB fabrication and assembly
- [ ] First power-up and hardware testing
- [ ] Boot the ROM monitor, CP/M-68K and Linux on real hardware
- [ ] FPGA graphics and Ethernet expansion cards
- [ ] Audio and DMA expansion cards
- [ ] Explore EmuTOS and MINIX
- [ ] Develop a custom operating system

The project started on 4 December 2026.

## About this repository

This repository is a project showcase and development log. The full source is currently kept locally. I plan to publish it once the hardware has been built, tested and shown to work.

## Credits and inspiration

Super68K owes a great deal to the homebrew computing and open-source communities. Special thanks to the creators of:

- [Y Ddraig](https://ddraig68k.com/), for the hardware references and inspiration
- [Mackerel-68k / Mackerel Linux](https://github.com/crmaykish/mackerel-linux), the foundation of the Linux port
- [ChartreuseK's 68k-Monitor](https://github.com/ChartreuseK/68k-Monitor), the original monitor
- [Karl Stenerud's Musashi](https://github.com/kstenerud/Musashi), the CPU emulation core

Thanks also to Digital Research and the [CP/M archive](https://www.cpm.z80.de/), the [Linux](https://www.kernel.org/) and [BusyBox](https://busybox.net/) communities, the developers of KiCad, Quartus, EASy68K and the GNU toolchain, and the wider retrocomputing community for sharing designs, documentation and experience.

These acknowledgements recognize publicly available work, not personal collaboration, affiliation or endorsement. Third-party work remains subject to its respective licenses.

---

**Designed and developed by Stelios Nikolopoulos.**
