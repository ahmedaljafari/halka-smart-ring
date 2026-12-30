# US 10 trial routing, version 0.2

**Result: the battery, TH1 and programming pads fit, and the whole board still routes on 4 copper layers.** This is a feasibility test, not a board to order.

| Item | Version 0.1 | Version 0.2 |
|---|---|---|
| Pads on the board | 325 | 335 |
| Nets fully connected | 42 of 42 | 47 of 47 |
| Copper errors in KiCad's design check | 0 | 0 |
| Vias (0.1 mm hole, 0.25 mm pad) | 141 | 157 |
| Vias in or touching solder pads | 28 | 31 |
| Courtyard overlaps | 26 | 29 |
| Narrowest trace / gap rule | 0.075 / 0.075 mm | 0.075 / 0.075 mm |

Version 0.1 is kept in `routing-trial-v0.1`.

## New pads (all 1.0 mm, parts side)
- Left end, top to bottom: BT+, TH-, TH, BT-. The two cell pads are at opposite ends of the row to lower the risk of a solder bridge between them.
- Between the antenna and USB: 1.8 V, GND, SWDIO, SWDCLK, NRESET, WAKE.
- BT- is the cell side of the protection circuit. It is **not** board ground. Never join BT- to GND: that bypasses the protection.

## Schematic
The schematic is now version 0.7 and matches this board: KiCad finds no differences in parts, footprints or nets. The placement boards for US 8 to US 13, including the unrouted US 10, do not have the new pads yet.

## Not solved
- The cell is not chosen. Its wire size, wire order and polarity must be checked against its data sheet.
- Solder height, wire bends and insulation at the battery end were not checked in the 3D ring.
- The programming traces, 1.8 V and VBUS run along the board edge beside the antenna's no-copper area. The effect on radio range is unknown.
- The antenna traces still need a short 50 ohm path.
- Charger noise, voltage drop, heat and bending life were not analysed.
- The flex maker must confirm the layer build, fine rules, filled vias and bend radius.
