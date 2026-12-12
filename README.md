# DDS Signal Generator

A small bench signal generator with frequency control, sine, triangle and square output, an OLED and a rotary encoder. A Pico-compatible RP2040 board programs the AD9833 DDS over SPI. Parts for the base build cost about **Rp174.000–217.500** before shipping and tools.

[![Bench signal generator with an RP2040 controller, AD9833 module, OLED, and rotary encoder](visuals/overview.svg)](visuals/README.md)

## Project files

- [Visual overview](visuals/README.md) of the signal generator and its controls
- [Bill of materials](bom/README.md) with quantities, prices, and purchase links
- [Wiring schematic](schematic/README.md) for the RP2040, AD9833, OLED, and encoder
- [LTspice simulation](schematic/ltspice/README.md) of the output stage, with a screenshot and reference measurements

## First build

Version 1 targets roughly 10 Hz–100 kHz on a high-impedance bench input. Verify useful output across that range on your module. The first build uses the module’s native output level.

1. Confirm the AD9833 breakout accepts a direct 3.3 V supply and record its oscillator frequency. Wire SPI, then bring up the OLED and encoder.
2. Implement frequency and waveform selection. Start in reset, write the frequency word, select the requested output mode and release reset.
3. Check 100 Hz and 1 kHz on a frequency counter or known-good scope with a high-impedance input. Repeat for sine, triangle and square. Record actual peak-to-peak voltage and DC offset for each mode.
4. If you have both projects, use the 100 Hz sine output to bring up the companion `pico-usb-oscilloscope` after checking the generator’s output polarity and range.
