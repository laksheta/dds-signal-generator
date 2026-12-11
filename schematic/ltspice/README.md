# AD9833 signal generator - output stage in LTspice

[Back to wiring and pin connections](../README.md)

[Open or download the editable .asc](dds-output.asc)

[![Schematic open in LTspice](screenshot.jpg)](screenshot.jpg)

## Run the simulation

Open the schematic in LTspice and click **Run**. Click a labeled wire to plot its voltage or a component to plot its current. The built-in measurements appear in **View → SPICE Error Log**.

The three simulation steps use WAVE=0 for sine, WAVE=1 for triangle and WAVE=2 for square. Change FREQ to change the output frequency. The source emulates the output of the DDS module. SPI programming and the DAC internals are outside its scope.

Probe V(BNC). The model uses an illustrative 0–0.6 V sine or triangle, a 0–3.3 V square, 200 Ω source resistance, 1 kΩ output series resistance, and a 100 kΩ load. Confirm the actual levels and DC offset on your breakout.

## LTspice 26.2.1 reference run

At 1 kHz, the run measured about 0.593 Vpp for sine, 0.592 Vpp for triangle and 3.26 Vpp for square.
