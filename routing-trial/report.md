# US 10 trial routing, version 0.3

**Result: the antenna traces are 3.2 mm instead of 14.1 mm, and the whole board still routes on 4 copper layers.** This is a feasibility test, not a board to order.

| Item | Version 0.2 | Version 0.3 |
|---|---|---|
| Antenna traces, total | 14.1 mm | 3.2 mm |
| Crystal traces, total | 13.4 mm, 7 vias | 4.6 mm, 2 vias |
| Nets fully connected | 47 of 47 | 47 of 47 |
| Copper errors in KiCad's design check | 0 | 0 |
| Differences from schematic 0.7 | 0 | 0 |
| Vias (0.1 mm hole, 0.25 mm pad) | 157 | 150 |
| Vias in or touching solder pads | 31 | 30 |
| Courtyard overlaps | 29 | 40 |
| SDA trace length | 23.5 mm | 35.4 mm |
| Narrowest trace / gap rule | 0.075 / 0.075 mm | 0.075 / 0.075 mm |

Earlier versions are in `routing-trial-v0.1` and `routing-trial-v0.2`.

## What moved
The crystal Y1 was between the radio chip and the antenna. It is now beside its own pins, and the antenna parts are in line between chip and antenna. 15 parts moved: Y1, C7, C9, C10, C11, C12, C13, C14, C15, C16, C17, L2, L5, R14, R15. The antenna, the pads and all other parts stayed in place.
All antenna traces are on layer 1, above the solid ground on layer 2, without vias.

## New pads since 0.1 (all 1.0 mm, parts side)
- Left end, top to bottom: BT+, TH-, TH, BT-. Between the antenna and USB: 1.8 V, GND, SWDIO, SWDCLK, NRESET, WAKE.
- BT- is the cell side of the protection circuit. It is **not** board ground. Never join BT- to GND: that bypasses the protection.

## Not solved
- No radio simulation was done. The traces are 0.2 mm wide; the width for 50 ohm depends on the maker's layer thicknesses. The matching parts (L5, R14, C9, C36) must be tuned on a real ring, on a finger.
- 11 more courtyard overlaps than before: the assembler must confirm the tight spacing (smallest pad gap between moved parts about 0.17 mm).
- The moved parts were not checked in the 3D ring.
- The placement boards for US 8 to US 13 still have the old arrangement and no battery, TH1 or programming pads.
- The cell is not chosen. Solder, wires and insulation at the battery end were not checked in the 3D ring.
- The programming traces, 1.8 V and VBUS run along the board edge beside the antenna's no-copper area. The effect on range is unknown.
- Charger noise, voltage drop, heat and bending life were not analysed.
- The flex maker must confirm the layer build, fine rules, filled vias and bend radius.
