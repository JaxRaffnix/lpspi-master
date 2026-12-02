# ADF4351 settings to SPI words

Edit `adf4351_settings.json`, then run `python tools/adf4351_wordgen.py`. The script calculates the synthesizer divider values and prints the six 32-bit words in the same R5-to-R0 order that the firmware transmits them. It does not program the board; copy the generated entries into `adf4351InitSequence` in `main.c` to change the hardware configuration.

## Settings in the JSON file

| Setting | Meaning |
| --- | --- |
| `reference_hz` | External reference frequency at REFIN, in Hz. |
| `output_hz` | Desired RF output frequency, in Hz. The script selects an RF divider that keeps the VCO in its 2.2–4.4 GHz range. |
| `channel_spacing_hz` | Desired frequency step. This determines MOD, approximately PFD / step. The script reports the actual step. |
| `reference_counter` | Reference R counter (1–1023). |
| `reference_doubler` / `reference_divide_by_2` | ADF4351 reference-path options used to calculate PFD. |
| `output_power_dbm` | RF output power code: −4, −1, +2, or +5 dBm. This is the programmed level, not a guarantee of measured power at the connector. |
| `rf_output_enabled` | Enables/disables the main RF output. |
| `phase_detector_polarity` | `positive` or `negative`; select this to match the external loop-filter polarity. |
| `charge_pump_current_ma` | Supported settings: 0.31, 0.63, 0.94, 1.25, 1.56, 1.88, 2.19, 2.50, 2.81, 3.13, 3.44, 3.75, 4.06, 4.38, 4.69, or 5.00 mA. Choose a value compatible with the loop filter. |
| `register3_template_word` / `register5_template_word` | Preserved register templates for this board/example. R3 settings such as lock-time behavior and R5 lock-detect configuration are not automatically redesigned. |

The RF output-power bits in R4 are `00` = −4 dBm, `01` = −1 dBm, `10` = +2 dBm, and `11` = +5 dBm. For example, with the other current settings unchanged, R4 is `0x009D0034` for +2 dBm and `0x009D003C` for +5 dBm.

## Current generated configuration

The supplied JSON settings produce the current firmware sequence:

| Register | Word | Purpose |
| --- | --- | --- |
| R5 | `0x00580005` | Preserved lock-detect template. |
| R4 | `0x009D0034` | `/2` RF divider, RF output enabled, +2 dBm setting. |
| R3 | `0x008004B3` | Preserved clock-divider/CSR template. |
| R2 | `0x00004E42` | 26 MHz PFD, R counter 1, positive polarity, 2.50 mA charge-pump setting. |
| R1 | `0x08008069` | 8/9 prescaler, phase 1, MOD 13. |
| R0 | `0x003D8008` | INT 123, FRAC 1; VCO 3.2 GHz and RF output 1.6 GHz. |

The generated R words are sent MSB first over SPI. The firmware uses SPI mode 0 (SCK idles low, DATA changes on falling edges, and the ADF4351 samples on rising edges). LE is asserted low during each 32-bit word and rises to latch it. SPI transfer completion only confirms that the MCU sent the bits; it does not confirm ADF4351 lock or RF output. Measure the actual RF level with suitable equipment. Also verify the selected PFD, output frequency, reference quality, loop filter, and board connections against the ADF4351 datasheet and your hardware design.