# Wiring schematic

[Back to DDS Signal Generator](../README.md) · [Bill of materials](../bom/README.md)

Use 3.3 V logic and supply for both breakouts, and route the AD9833 output through 1 kΩ to the BNC center. The encoder contacts connect to ground with GPIO pull-ups.

[![Open full-size wiring schematic](wiring.svg)](wiring.svg)

[Run the LTspice model or view its screenshot](ltspice/README.md)

## Connections

| From | To | Notes |
| --- | --- | --- |
| Pico GP18 / GP19 / GP17 | AD9833 SCLK / SDATA / FSYNC | SPI clock / MOSI / manual chip select |
| Pico GP4 / GP5 | OLED SDA / SCL | I²C0; pull-ups to 3.3 V |
| Pico GP10 / GP11 / GP12 | Encoder A / B / push | Internal pull-ups; encoder common and switch return to GND |
| Pico 3V3 OUT / GND | AD9833 and OLED VCC / GND | Confirm both modules accept 3.3 V, with no pull-ups to 5 V |
| AD9833 OUT / GND | R1 1 kΩ → BNC center / BNC shield | High-impedance load, preferably ≥100 kΩ |

## Wiring checks

- Use the actual module oscillator frequency in `FTW = round(f_out × 2²⁸ / f_MCLK)`. Select square output using the control bits for the desired output and divider in the datasheet. [Analog Devices AD9833 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ad9833.pdf)
- Keep the output lead short. Leave 50 Ω termination disabled. [Raspberry Pi Pico pinout](https://pip-assets.raspberrypi.com/categories/610-raspberry-pi-pico/documents/RP-008309-DS-1-Pico-R3-A4-Pinout.pdf)
