# Microphone Array Board

An FPGA-based board that reads eight digital MEMS microphones and streams their raw data to a PC over USB 2.0 Hi-Speed. It was designed in KiCad, to be assembled by JLCPCB.

## Status

**v1.0 : Schematic in progress, not ordered**

## Overview

Eight Infineon IM69D130 PDM microphones, wired as four stereo pairs, are read by an AMD Spartan-7 FPGA (XC7S25). The FPGA passes the raw microphone bit streams to an FTDI FT232H in FT245 synchronous FIFO mode, which sends them to the PC over USB-C. All audio processing is done on the PC.

The design is split into five schematic sheets:

| Sheet | Contents |
| --- | --- |
| `microphone_array` | Eight IM69D130 microphones in four stereo pairs |
| `fpga_banks_config` | FPGA I/O banks, configuration, SPI flash, JTAG and oscillator |
| `fpga_power` | FPGA supply pins and decoupling |
| `fifo_to_usb_controller` | FT232H USB bridge, its EEPROM and the USB-C connector |
| `power_distribution` | Power input and voltage rails |

The full schematic is available as a PDF: [docs/microphone_array_board_schematic_v1.0.pdf](docs/microphone_array_board_schematic_v1.0.pdf)

## Repository structure

| Folder | Contents |
| --- | --- |
| `hardware/` | KiCad project (schematic and PCB) |
| `hardware/libs/` | Project-specific symbols, footprints and 3D models |
| `hardware/jlcpcb/` | JLCPCB production files (added when the board is ordered) |
| `docs/` | Schematic PDF |
| `datasheets/` | Component datasheets |

## Opening the project

1. Clone the repository.
2. Open `hardware/microphone_array_board_v1.0.kicad_pro` in KiCad 10 or newer.

## Manufacturing

Production files for JLCPCB will be placed in `hardware/jlcpcb/` once the board is ordered.
