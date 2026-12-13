# Build and test plan

[Project overview](../README.md) · [Wiring schematic](../schematic/README.md) · [Bill of materials](../bom/README.md)

## First build

Version 1 targets roughly 10 Hz–100 kHz on a high-impedance bench input. Verify useful output across that range on your module. The first build uses the module’s native output level.

1. Confirm the AD9833 breakout accepts a direct 3.3 V supply and record its oscillator frequency. Wire SPI, then bring up the OLED and encoder.
2. Implement frequency and waveform selection. Start in reset, write the frequency word, select the requested output mode and release reset.
3. Check 100 Hz and 1 kHz on a frequency counter or known-good scope with a high-impedance input. Repeat for sine, triangle and square. Record actual peak-to-peak voltage and DC offset for each mode.
4. If you have both projects, use the 100 Hz sine output to bring up the companion `pico-usb-oscilloscope` after checking the generator’s output polarity and range.
