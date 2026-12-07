# Practice Project 02 — Transformerless 5V Power Supply (Design Study)

KiCad 10.0 schematic and PCB design dated November 22, 2026. Intended to explore bridge rectification, filtering, linear regulation and two-layer routing. The original design is preserved for review; it is not a verified working power supply.

**Safety: non-isolated topology. Do not connect to mains or use as a power source for accessible equipment. The circuit has a critical input wiring error and must not be energized as drawn.**

![Original front render](3d_model_front_view.webp)

## Schematic
![Original schematic](Schematics.png)

The intended architecture includes a 1N4007 bridge, C2/C4 input filtering, L7805 regulator, C3 output filtering, Zener branches and an LED indicator. The 5 V output is a design intent, not a measured result.

## PCB
![Original layout](PCB_layout.webp)

| Parameter | As designed |
|---|---|
| Dimensions | 53.5 × 35.5 mm |
| Thickness | 1.6 mm |
| Copper layers | 2 |
| Track widths | 0.5 and 1 mm |
| Track segments | 49 |
| Copper zones | 1 |
| Electrical footprints | 18 |

![Original back render](3d_model_back_view.webp)

## Critical design review

- C1 and R1 form a branch returning to the same input node. PCB pad nets confirm C1 pin 1 and R1 pin 2 share Net-(D1-A), while their other pins share Net-(C1-Pad2). The bridge is connected directly to J1. There is no functioning series input dropper.
- D5 and D6 have unspecified Zener voltages and are each in series with a 20 kΩ resistor; effective rail clamping is not established.
- Input voltage, component voltage ratings, regulator thermal limits, output current and safety compliance are unverified.
- The LED is connected before the regulator and does not verify 5 V output.
- No mains testing, fabrication readiness or working output is claimed. A safer future study should use a certified isolated low-voltage supply.

## Files
Open project_2.kicad_pro in KiCad 10.0. See bom.csv and docs/validation.md. Original CAD and screenshots are unchanged.
