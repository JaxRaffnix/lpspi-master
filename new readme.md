# FRDM-MCXN236 ADF4351 PLL Configuration

## TODO

TODO: should this project be independant of the ADF4351? i have moved the worgen.py to the parent project sdr-analog-frontend.

## Overview
This application uses the FRDM-MCXN236 LPSPI3 peripheral to program an ADF4351 PLL. At startup it sends six 32-bit register words in the datasheet's required order, most-significant bit first.

PCS0 is assumed to connect to the ADF4351 LE input. PCS0 is active low, so it goes low during each 32-bit write and returns high at the end to latch that register. After programming, the application polls separate GPIO inputs every 10 ms for MUXOUT and PLL lock-detect status.

## PLL configuration

The register values use a 26 MHz REFIN, R counter = 1, and no reference doubler or divide-by-2, giving a 26 MHz PFD. The VCO runs at 3.2 GHz with the RF output divider set to /2, producing 1.6 GHz. The N divider is 123 + 1/13 (MOD = 13), giving a 2 MHz channel step.

| Register | Word |
| --- | --- |
| R5 | `0x00580005` |
| R4 | `0x009D0034` |
| R3 | `0x008004B3` |
| R2 | `0x00004E42` |
| R1 | `0x08008069` |
| R0 | `0x003D8008` |

+These settings assume a positive phase-detector polarity, a 2.5 mA charge-pump current compatible with the external loop filter, and +2 dBm RF output power. Change the register fields if the loop-filter design or desired output power differs. See [PLL_SETTINGS.md](PLL_SETTINGS.md) and [adf4351_settings.json](adf4351_settings.json) for the settings-to-register-word generator and editable PLL parameters.

## Running the demo
Connect the 26 MHz TCXO to ADF4351 REFIN, provide the ADF4351 supply and external loop filter, and ensure CE is enabled by the board's independent circuitry. Connect the FRDM-MCXN236 and ADF4351 grounds.

Open a serial terminal for the MCU-Link serial port at 115200 baud, 8 data bits, no parity, one stop bit, and no flow control. After reset, the firmware sends the register sequence once and prints each word, then prints the initial MUXOUT and PLL_LOCK levels and any later changes. A successful transfer status only means the MCU's LPSPI transfer completed; it does not prove that the PLL locked or that RF is present.

## Supported Boards
- [FRDM-MCXN236](#board-specific-information-for-frdmmcxn236)

---

## Board-Specific Information for frdmmcxn236

### Overview
The FRDM-MCXN236 acts as the LPSPI master and sends the ADF4351 initialization sequence using polling transfers.

### Toolchain supported
- IAR embedded Workbench  9.30.1
- MCUXpresso  11.6.0

### Hardware requirements
- Type-C USB cable
- FRDM-MCXN236 board
- ADF4351 circuit with a 26 MHz reference, loop filter, and RF output path
- Personal Computer

### Board settings
Use these existing FRDM-MCXN236 LPSPI3 pins and connect the two status outputs to the GPIO inputs:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
FRDM-MCXN236 signal    MCU pin / board location    ADF4351 signal
SOUT (MOSI/DATA)       J2 - 8            DATA
SCK                   J2 - 12           CLK
PCS0 (LE)             J2 - 6            LE
GPIO1_4 input         PIO1_4             MUXOUT
GPIO1_5 input         PIO1_5             PLL lock-detect output
GND                   J2 - 14           GND
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The LE-to-PCS0 connection is an assumption of this example. PCS0 must drive LE low during the word and high after the 32nd clock. Connect the status signals to GPIO1_4 and GPIO1_5 respectively, and share ground. Keep both inputs within the MCU's I/O voltage limits; use appropriate level translation if needed. CE is not controlled by SPI or by this firmware.

### Prepare the Demo
1. Connect a mini USB cable between the PC host and the MCU-Link USB port on the board.
2. Open a serial terminal on PC for MCU-Link serial device with these settings:
    - 115200 baud rate
    - 8 data bits
    - No parity
    - One stop bit
    - No flow control
3. Download the program to the target board.
4. Press reset or launch the debugger. The firmware programs the ADF4351 once at startup.





## test:
i have probed the data ouut pin. for many clock cycles it is high, then following sequence: low, high, low, high. each one is the same length. is that the expected behavior?