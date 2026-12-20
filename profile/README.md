[![Embedded Launchpad](https://raw.githubusercontent.com/Embedded-Launchpad/.github/main/profile/launchpad.svg)](https://embeddedlaunchpad.com/)

**[Boards](https://embeddedlaunchpad.com/boards)　 [Learn](https://embeddedlaunchpad.com/learn)　 [Designs](https://embeddedlaunchpad.com/reference-designs)　 [Docs](https://embeddedlaunchpad.com/docs)　 [Community](https://embeddedlaunchpad.com/questions)　 [Universities](https://embeddedlaunchpad.com/universities)**

# Welcome to Embedded Launchpad

Choose your board to find a course, or follow the same digital signal processing labs across five AMD platforms.

## Supported boards

| Board | AMD device | Courses |
| --- | --- | --- |
| Explorer Board | Artix UltraScale+ AU7P | [DSP](https://github.com/Embedded-Launchpad/DSP-Course/tree/main/Explorer) |
| AUBoard 15P | Artix UltraScale+ AU15P | [AUBoard 15P Labs](https://github.com/Embedded-Launchpad/AU-Board-Course) · [DSP](https://github.com/Embedded-Launchpad/DSP-Course/tree/main/AU) |
| ZUBoard 1CG | Zynq UltraScale+ MPSoC ZU1CG | [Technical Training](https://github.com/Embedded-Launchpad/ZU-Technical-Training) · [ZUBoard 1CG Labs](https://github.com/Embedded-Launchpad/ZU-Board-Course) · [DSP](https://github.com/Embedded-Launchpad/DSP-Course/tree/main/ZU) |
| Astria S7-50 | Spartan-7 S7-50 | [DSP](https://github.com/Embedded-Launchpad/DSP-Course/tree/main/Astria_S7_50) |
| Astria S7-6 | Spartan-7 S7-6 | [DSP](https://github.com/Embedded-Launchpad/DSP-Course/tree/main/Astria_S7_6) |

## Courses

The course repositories are private. Sign in with the GitHub account that has course access to open them. The board guides below are public.

### ZUBoard 1CG Technical Training

**9 hardware labs · 10 software labs · Vivado and Vitis 2026.2**

1. **[Hardware labs](https://github.com/Embedded-Launchpad/ZU-Technical-Training/tree/main/HW)** — Start with [HW0 setup (PDF)](https://github.com/Embedded-Launchpad/ZU-Technical-Training/blob/main/HW/PDF/HW00.pdf). Configure the Zynq MPSoC, transfer data with DMA and debug a custom PWM controller that drives an RGB LED.
2. **[Software labs](https://github.com/Embedded-Launchpad/ZU-Technical-Training/tree/main/SW)** — Finish HW8 and export the hardware archive (XSA) with the bitstream before starting [SW1 (PDF)](https://github.com/Embedded-Launchpad/ZU-Technical-Training/blob/main/SW/PDF/SW01.pdf). Build standalone Cortex-A53 applications, boot from an SD card and read temperature and pressure sensors over I²C and SPI.

[Open ZU Technical Training](https://github.com/Embedded-Launchpad/ZU-Technical-Training)

### DSP Course

**12 labs · All five boards · Vivado 2026.2**

Generate your first signal, explore fixed-point arithmetic and build filters and frequency analysers. Simulate your VHDL, check timing in Vivado IP Integrator and use Python to compare FPGA outputs with expected results.

[Open the DSP course](https://github.com/Embedded-Launchpad/DSP-Course) · [Start here (PDF)](https://github.com/Embedded-Launchpad/DSP-Course/blob/main/00_Start_Here.pdf) · [Explorer USB-C setup](https://embeddedlaunchpad.com/docs/an002-explorer-usb-c-power-programming)

### AUBoard 15P Labs

**6 labs · Artix UltraScale+**

Start by inverting an image over Ethernet. Explore QSPI recovery, measure an SFP+ loopback, test FMC GPIO, pass video through HDMI and build a PCIe Gen4 endpoint.

[Open the AUBoard course](https://github.com/Embedded-Launchpad/AU-Board-Course) · [Start here (PDF)](https://github.com/Embedded-Launchpad/AU-Board-Course/blob/main/00_Start_Here.pdf) · [GTH transceiver guide](https://embeddedlaunchpad.com/docs/an004-auboard-gth-bring-up)

### ZUBoard 1CG Labs

**5 labs · Standalone Arm Cortex-A53 applications**

Access FPGA block RAM from the processor, read the board temperature and control an RGB LED from a push button. Build a stopwatch with an AXI Timer, then process images over Gigabit Ethernet.

[Open the ZUBoard course](https://github.com/Embedded-Launchpad/ZU-Board-Course) · [Start here (PDF)](https://github.com/Embedded-Launchpad/ZU-Board-Course/blob/main/00_Start_Here.pdf) · [ZUBoard setup and tools](https://embeddedlaunchpad.com/docs/zuboard-1cg-course-labs)

## Two ways to learn

**Traditional development** · Write the RTL or software, predict the result and check it in simulation and on the board.

**AI-assisted development** · Use an assistant to draft a design or testbench, then review the code and test it against your own predictions.

[Explore the university programme](https://embeddedlaunchpad.com/universities) · [Ask the community](https://embeddedlaunchpad.com/questions)
