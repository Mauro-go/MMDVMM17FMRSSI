# MMDVMM17FMRSSI - Firmware flashing guide

Manual firmware update procedure tested on IR3ZZO
on December 24, 2026.

## Tested hardware

- Raspberry Pi 3
- RB STM32 DVM board
- STM32F446 microcontroller
- External oscillator: 12 MHz
- BOOT0: GPIO20
- RESET: GPIO21
- Serial device: /dev/serial0
- Bootloader serial settings: 38400 baud, 8E1
- Flashing utility: stm32flash

## Important precautions

This procedure is specific to the IR3ZZO hardware configuration.

Verify the board, oscillator, GPIO assignments and serial
device before applying this procedure to another repeater.

Keep a known working firmware binary available for recovery.

Perform the update during a maintenance window.

Do not interrupt power during firmware programming.

## 1. Preparation

Install the STM32 flashing utility if not already available:

    apt install stm32flash

Download the firmware binary and SHA256SUMS.txt
from the project release page.

Verify the downloaded firmware:

    sha256sum -c SHA256SUMS.txt

Keep the previous working firmware binary for recovery.

Run the following commands as root.

## 2. Stop MMDVMHost

Stop the timer first to prevent automatic service restart:

    systemctl stop mmdvmhost.timer
    systemctl stop mmdvmhost.service

Verify that the service is stopped:

    systemctl is-active mmdvmhost.service

The expected result is inactive.

## 3. Enter STM32 bootloader mode

The following GPIO sequence was tested on IR3ZZO.

    pinctrl set 20 op dl
    pinctrl set 21 op dh
    sleep 1
    pinctrl set 20 op dh
    sleep 1
    pinctrl set 21 op dl
    sleep 1
    pinctrl set 21 op dh
    sleep 1

GPIO20 controls BOOT0.
GPIO21 controls RESET.

## 4. Flash and verify the firmware

From the directory containing the downloaded binary:

    stm32flash -c -b 38400 -m 8e1 -w MMDVMM17FMRSSI-RB-DVM446-12MHz-54520f1.bin -v /dev/serial0

Wait until programming and verification are complete.

Expected result:

    Wrote and verified ... (100.00%) Done.

The reference firmware binary contains 303972 bytes.

Do not continue with normal operation if programming
or verification fails.

## 5. Exit bootloader mode

After successful firmware programming and verification:

    pinctrl set 20 op dl
    sleep 1
    pinctrl set 21 op dl
    sleep 1
    pinctrl set 21 op dh
    sleep 1
    pinctrl set 20 ip
    pinctrl set 21 ip
    sleep 5

## 6. Restart MMDVMHost

    systemctl start mmdvmhost.service
    systemctl start mmdvmhost.timer
    sleep 15

## 7. Post-update verification

Check service status and restart counter:

    systemctl status mmdvmhost.service --no-pager
    systemctl show mmdvmhost.service -p ActiveState -p NRestarts
    journalctl -u mmdvmhost.service -n 100 --no-pager

Expected firmware GitID: 54520f1.

Verify that M17 appears in the supported modem modes.

Check the following:

- Stable communication between MMDVMHost and the modem.
- No unexpected service restarts.
- Correct RX and TX operation.
- Correct FM RSSI reporting.
- M17 RX and TX functionality.
- Audio quality in all configured modes.
- Correct operation of mode LEDs.

## 8. Firmware recovery

If the new firmware does not operate correctly,
stop MMDVMHost and repeat the flashing procedure
using the previous known working firmware binary.

Verify the restored firmware before returning
the repeater to normal operation.

73 de IV3SCP
