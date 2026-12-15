# SUPER68K REV2

### The art of 16-bit computing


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

## Acknowledgements, credits and inspirations

Super68K is an independent personal project. I owe a huge debt of gratitude to the engineers, hobbyists, software developers and archivists who have spent years designing computers, publishing schematics, maintaining software, documenting mistakes and sharing what they have learned.

The individuals and projects acknowledged below are credited for their publicly available work, technical documentation, software and contributions to the homebrew computing community. These acknowledgements do not imply personal collaboration, affiliation, sponsorship or endorsement.

The willingness of the retrocomputing community to share knowledge is one of the reasons a project like this is possible. Please visit the original projects below, read their development logs and give their creators the recognition they deserve.

### Direct technical references and software foundations

| Project / creator | Contribution to Super68K |
| --- | --- |
| **[Y Ddraig](https://ddraig68k.com/) — Stephen Moody** | A major inspiration and hardware reference for Rev2. Its motherboard schematics, CPLD glue logic, DRAM controller and peripheral interfaces were studied extensively during the design of Super68K. The [hardware repository](https://github.com/ddraig68k/hardware) and [technical reference collection](https://ddraig68k.com/reference/) have been particularly valuable. |
| **[Mackerel-68k](https://github.com/crmaykish/mackerel-68k) — crmaykish** | The foundation for my Linux work. The [Mackerel Linux kernel port](https://github.com/crmaykish/mackerel-linux), boot process and cross-compilation environment made it possible to adapt Linux to the Super68K memory map and peripherals. |
| **[68k-Monitor](https://github.com/ChartreuseK/68k-Monitor) — Hayden Kroepfl (ChartreuseK)** | The original ROM monitor on which my earlier Super68K monitor was based. Its heritage remains in the Rev2 firmware, including the familiar command interface. |
| **[Musashi](https://github.com/kstenerud/Musashi) — Karl Stenerud and contributors** | The MC68000 CPU emulation engine at the heart of the Super68K virtual machine. My emulator integrates and adapts Musashi rather than reinventing the CPU core. |
| **Digital Research — CP/M-68K team** | The original CP/M-68K operating system. The Super68K port adapts the BIOS and storage interface to this machine; the operating system itself is the work of Digital Research. |
| **[The Linux kernel](https://www.kernel.org/) — Linus Torvalds and the Linux community** | The operating system running in the virtual machine, with particular thanks to the m68k and no-MMU Linux developers who continue to make systems like this possible. |
| **[BusyBox](https://busybox.net/) — BusyBox contributors** | The compact shell and userspace utilities used by the Super68K Linux environment. |

A particularly big thank-you to the creators and contributors behind Y Ddraig, Mackerel, 68k-Monitor and Musashi for making their work publicly available. Their designs and software have helped shape Super68K, from the motherboard and the first monitor prompt to running Linux and serving a website from a virtual 68000 computer.

### Development tools and supporting software

Many excellent tools make the hardware, firmware, simulation and software work possible. Thanks to their authors, maintainers and contributors:

| Tool / project | Role |
| --- | --- |
| [KiCad](https://www.kicad.org/) and its [library contributors](https://www.kicad.org/libraries/) | Schematics, PCB layout, footprints, symbols and 3D visualization. |
| [Altera](https://www.altera.com/) / Quartus II | CPLD and FPGA design, synthesis, fitting and programming, including support for the older programmable logic devices used here. |
| [Icarus Verilog](https://steveicarus.github.io/iverilog/) | HDL simulation and regression testing. |
| [ModelSim / Questa](https://eda.sw.siemens.com/en-US/ic/questa/) | HDL simulation and waveform-based debugging. |
| [EASy68K](https://github.com/ProfKelly/EASy68K) — Charles Kelly, Paul McKee, Eric Nelson and contributors | 68000 assembly development and simulation. |
| [GNU GCC](https://gcc.gnu.org/) and [GNU Binutils](https://www.gnu.org/software/binutils/) | Native m68k cross-compilation, linking and binary utilities. |
| [crosstool-NG](https://crosstool-ng.github.io/) | Building the cross-compilation toolchain. |
| [uClibc](https://uclibc.org/) and [uClibc-ng](https://uclibc-ng.org/) developers | Compact C library ecosystem for embedded Linux toolchains. |
| [elf2flt](https://github.com/uclinux-dev/elf2flt) | Conversion to the flat executable format used by no-MMU Linux. |
| [SoftFloat](https://www.jhauser.us/arithmetic/SoftFloat.html) — John R. Hauser; [MAME](https://www.mamedev.org/) contributors | Floating-point support code bundled with Musashi, including the MAME adaptation; acknowledged for its upstream heritage, not a claim that Super68K has an FPU. |
| [Python](https://www.python.org/), [Tkinter](https://docs.python.org/3/library/tkinter.html), [Pillow](https://python-pillow.org/), [pySerial](https://github.com/pyserial/pyserial) | Workbench, host tools, automation and serial hardware-in-the-loop experiments. |
| [CMake](https://cmake.org/) | Emulator build configuration. |
| [cpmtools](https://www.moria.de/~michael/cpmtools/) — Michael Haardt and contributors | CP/M disk-format utilities and reference material. |
| [Tera Term](https://teratermproject.github.io/index-en.html) | Serial terminal work and firmware testing. |

### Technical documentation and archives

The original component manuals are indispensable. Thanks to Motorola and its successors, Altera, Philips/NXP, Texas Instruments, VIA, Alliance Memory, Microchip/SST, Maxim/Analog Devices and the CompactFlash Association for the technical information behind the hardware.

- [Motorola MC68000 User's Manual](https://www.nxp.com/docs/en/reference-manual/MC68000UM.pdf) — CPU bus cycles, exceptions, interrupts and arbitration.
- [NXP SCC68681 datasheet](https://www.nxp.com/docs/en/data-sheet/SCC68681.pdf) — dual UART architecture and programming reference.
- [VIA VT82C42 datasheet (archived copy)](https://computers.baffa.tec.br/pages/datasheet/VT82C42.pdf) — keyboard and mouse controller reference.
- [Analog Devices DS3234](https://www.analog.com/en/products/ds3234.html) — SPI real-time clock.
- [Y Ddraig reference documentation](https://ddraig68k.com/reference/) — a very useful collection of component manuals and programming references.
- [Bitsavers](https://bitsavers.org/) — preservation of historical computer documentation, including the [Digital Research CP/M-68K manuals](https://bitsavers.org/pdf/digitalResearch/cpm-68k/).
- [The Unofficial CP/M Web Site / Digital Research archive](https://www.cpm.z80.de/) — preservation of original CP/M distributions and documentation.
- [Computer History Museum](https://computerhistory.org/) — preserving computing history and making historical software and knowledge accessible.

### Other remarkable projects worth exploring

The following projects are part of the wider retrocomputing community and are valuable sources of ideas, examples and inspiration. This is a recommended reading list, **not** a claim that their hardware or software has been incorporated into Super68K.

| Project | Why it is worth a look |
| --- | --- |
| [Kiwi](https://www.ist-schlau.de/) — Simon Ferber | A homebrew 68008 computer and an acknowledged inspiration for Y Ddraig itself. |
| [68 Katy](https://www.bigmessowires.com/68-katy/) — Steve Chamberlin, Big Mess o' Wires | An extraordinary demonstration of Linux on a small home-built 68k system. |
| [rosco_m68k](https://github.com/rosco-m68k/rosco_m68k) | A well-documented 68000 single-board computer and active hardware/software community. |
| [rosco_m68k Pro](https://github.com/rosco-m68k/rosco_m68k_pro) | An evolution of the rosco design built around the 68030. |
| [MAXI000](https://www.aslak.net/index.php/2021/01/26/maxi000-build-complete-and-thinking-about-next-steps/) — Lawrence Manning | Homebrew 68000 hardware, FPGA video and EmuTOS porting experiments. |
| [BITSY Mark I](https://github.com/codesmythe/BITSY_MK_I) | A 68000 computer designed to run EmuTOS. |
| [Xosera](https://github.com/XarkLabs/Xosera) — XarkLabs and contributors | FPGA-based retro graphics hardware; particularly interesting for future video expansion ideas. |
| [cpm68ksim](https://github.com/egrath/cpm68ksim) | A compact 68000 emulation environment for CP/M-68K. |
| [EmuTOS](https://github.com/emutos/emutos) | A free TOS-compatible operating system and a possible future Super68K port. |
| [FUZIX](https://github.com/EtchedPixels/FUZIX) — Alan Cox and contributors | Small Unix-like systems for resource-constrained computers, including 68k targets. |
| [MINIX](https://www.minix3.org/) — Andrew S. Tanenbaum and contributors | The MINIX operating-system family; its historical 68k versions are of interest for future research. |
| [RetroBrew Computers](https://www.retrobrewcomputers.org/) | An extensive community of homebrew systems, boards and shared engineering experience. |
| [S100 Computers](https://www.s100computers.com/) — John Monahan and contributors | A wealth of modular computer designs, expansion interfaces and historical CPU boards. |
| [EmulatorKit](https://github.com/EtchedPixels/EmulatorKit) | Emulation of many different homebrew computer architectures. |
| [Homebrew8088](https://github.com/homebrew8088/8088-PC-Compatible) | Another example of building a complete classic computer from individual components. |

Thank you also to everyone who publishes a schematic, answers a forum question, preserves an old datasheet, writes a driver, or shares the story of a board that did not work the first time. Those contributions are every bit as important as a finished project.

All third-party projects, software, hardware designs and documentation remain the work of their respective authors and are subject to their own licenses. Links and acknowledgements are provided to recognize their contributions, not to imply endorsement or ownership. This showcase does not redistribute their source code or original distributions.

## About this repository

This is a public showcase and development log. The complete development environment, source projects and working disk images are maintained locally and are not distributed here.

Designed and developed by **Stelios Nikolopoulos**.
