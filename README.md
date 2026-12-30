# DDS Signal Generator

A bench signal generator design based on an AD9833 and a Pico-compatible RP2040 board. An OLED and rotary encoder provide frequency and waveform selection for sine, triangle, and square outputs.

[![Bench signal generator with an RP2040 controller, AD9833 module, OLED, and rotary encoder](visuals/overview.svg)](visuals/README.md)

## Status

The output stage is modeled in LTspice. The first version targets roughly 10 Hz–100 kHz into a high-impedance input. Output levels and the usable frequency range are pending bench verification.

## Project files

- [Visual overview](visuals/README.md)
- [Wiring schematic](schematic/README.md)
- [LTspice output model](schematic/ltspice/README.md)
- [Build and test plan](tests/README.md)
- [Bill of materials](bom/README.md)

---

**Created by** kl · [krishnalaksheta@gmail.com](mailto:krishnalaksheta@gmail.com)  
**Generated with** AI: Codex (OpenAI), Gemini (Google)
