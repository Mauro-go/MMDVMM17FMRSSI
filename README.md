# MMDVMM17FMRSSI

### MMDVM firmware with restored M17 support and FM RSSI

Developed and tested by **Mauro Benvenuti - IV3SCP**
on the **IR3ZZO repeater**, Monte Sabotino, Gorizia, Italy.

## Project overview

Based on the original G4KLX MMDVM firmware, this project
restores M17 RX/TX support while preserving FM RSSI
and the upstream audio improvements introduced in 2026.

Upstream base commit: `44c3324`.
M17 and AX.25 were removed upstream in commit `5fb5986`.

## Main features

- Restored M17 RX/TX support.
- Preserved FM RSSI functionality.
- Retained upstream 2026 audio improvements.
- Restored AX.25 source code, disabled by default.
- Preserved original copyrights and licensing.
- Full upstream Git history retained.

## Supported modes

| Mode | Default configuration |
| --- | --- |
| D-Star | Enabled |
| DMR | Enabled |
| System Fusion / C4FM | Enabled |
| P25 | Enabled |
| NXDN | Enabled |
| M17 | Enabled |
| POCSAG | Enabled |
| FM | Enabled |
| AX.25 | Disabled |

Enabled modes do not imply that every mode has been independently tested.

## Tested hardware

| Parameter | Value |
| --- | --- |
| Board | RB STM32 DVM |
| MCU | STM32F446 |
| Makefile target | dvm |
| External oscillator | 12 MHz |
| Serial speed | 460800 baud |
| Serial repeater | 9600 baud |
| RSSI reporting | Enabled |
| DC blocker | Enabled |
| Alternate M17 LEDs | Enabled |
| Alternate POCSAG LEDs | Enabled |
| Alternate FM LEDs | Enabled |
| Firmware version | 20260424 |

Reference firmware identification:

    MMDVM RB_STM32_DVM(446) 20260424 12.0000 MHz GitID #54520f1

## Firmware flashing and recovery

See the [Firmware flashing guide](FLASHING.md) for the
hardware-specific update, verification and recovery procedure.

## Building on Debian / Ubuntu

Install the ARM cross-compilation toolchain:

    sudo apt update
    sudo apt install git make gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib

Clone the repository:

    git clone -b IV3SCP-M17 https://git.arifvg.it/iv3scp/MMDVMM17FMRSSI.git
    cd MMDVMM17FMRSSI
    git submodule update --init STM32F4XX_Lib

Review Config.h before building.

For the RB STM32 DVM F446 board:

    make clean
    make dvm

The resulting firmware files are:

- bin/mmdvm_f4.bin
- bin/mmdvm_f4.hex
- bin/mmdvm_f4.elf

Reference compiler: ARM GCC 14.2.1 (20241119).

Reference STM32F4 library commit:

`18aeb6ea3a236088fc9f376077c651098e3a495e`

Do not use the default make target for this board,
as it targets the Nucleo F446RE configuration.

Other hardware targets are inherited from upstream
but have not been independently validated by this project.

## Reference firmware checksum

Original tested binary built from commit `54520f1`.

- File: mmdvm_f4.bin
- Size: 303972 bytes
- SHA256:

    b458e4b0c06dbdc31ebcde2faf34a4d16743d040702040e4907bea3362ba75de

Subsequent builds may produce different checksums.

## Repositories

- [Primary repository - ARI FVG Gitea](https://git.arifvg.it/iv3scp/MMDVMM17FMRSSI)
- [GitHub mirror](https://github.com/Mauro-go/MMDVMM17FMRSSI)
- [Original G4KLX MMDVM](https://github.com/g4klx/MMDVM)
- [Companion MMDVMHostM17](https://git.arifvg.it/iv3scp/MMDVMHostM17)

## Credits and licensing

Full credit goes to Jonathan Naylor G4KLX and all original MMDVM contributors.

The IV3SCP contribution restores and integrates the previously available M17 and AX.25 code into the newer firmware base.

Original GPL licensing and third-party copyright notices are retained.

73 de IV3SCP

---

## Original MMDVM documentation

This is the source code of the MMDVM firmware that supports D-Star, DMR, System Fusion, P25, NXDN, M17, POCSAG, AX.25, and FM modes.

It runs on the Arduino Due, the ST-Micro STM32F4xxx and STM32F7xxx processors, as well as the Teensy 3.5/3.6. What these platforms have in common is the use of an ARM Cortex-M3, M4, or M7 processors with a minimum clock speed greater of 80 MHz, and access to at least one analogue to digital converter, one digital to analogue converter, as well as a number of GPIO pins.

In order to build this software for the Arduino Due, you will need to edit a file within the Arduino GUI and that is detailed in the BUILD.txt file. The STM32 support is supplied via the ARM GCC compiler. The Teensy support uses Teensyduino.

This software is licenced under the GPL v2 and is primarily intended for amateur and educational use.

Portions of the ARM support code include the following copyright:

   Copyright (c) 2011 - 2013 ARM LIMITED

   All rights reserved.
   Redistribution and use in source and binary forms, with or without
   modification, are permitted provided that the following conditions are met:
   - Redistributions of source code must retain the above copyright
     notice, this list of conditions and the following disclaimer.
   - Redistributions in binary form must reproduce the above copyright
     notice, this list of conditions and the following disclaimer in the
     documentation and/or other materials provided with the distribution.
   - Neither the name of ARM nor the names of its contributors may be used
     to endorse or promote products derived from this software without
     specific prior written permission.

   THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
   AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
   IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
   ARE DISCLAIMED. IN NO EVENT SHALL COPYRIGHT HOLDERS AND CONTRIBUTORS BE
   LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
   CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
   SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
   INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
   CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
   ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
   POSSIBILITY OF SUCH DAMAGE.
