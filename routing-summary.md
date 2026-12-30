# Halka trial routing, all sizes (US 8 to US 13)

> **Newer boards for ring 0.9 (US 8 to 11), 31 December 2026:** see `routing-bend-2.0/report.md`. The US 8 to 11 boards below match ring 0.8.

**Result: all six sizes route completely on 4 copper layers with the same rules.** These are feasibility tests, not boards to order. US 7 is still set aside.

| | US 8 | US 9 | US 10 | US 11 | US 12 | US 13 |
|---|---|---|---|---|---|---|
| Nets fully connected | 47/47 | 47/47 | 47/47 | 47/47 | 47/47 | 47/47 |
| Copper errors in KiCad | 0 | 0 | 0 | 0 | 0 | 0 |
| Differences from schematic 0.7 | 0 | 0 | 0 | 0 | 0 | 0 |
| Courtyard overlaps | 46 | 39 | 40 | 37 | 36 | 37 |
| Vias | 144 | 144 | 150 | 145 | 145 | 161 |
| Signal and power traces (mm) | 386 | 397 | 420 | 417 | 427 | 466 |
| Antenna traces (mm), no vias | 2.8 | 3.2 | 3.2 | 3.2 | 3.2 | 3.2 |
| Crystal traces (mm), 2 vias | 4.5 | 4.5 | 4.5 | 4.5 | 4.5 | 4.5 |
| SDA / SCL (mm) | 25 / 22 | 34 / 23 | 35 / 22 | 25 / 26 | 34 / 22 | 39 / 21 |
| Antenna to nearest connector-side pad (mm) | 1.80 | 1.87 | 2.88 | 4.08 | 5.14 | 6.20 |
| Programming pads | back | back | front | front | front | front |

- No parts were moved for routing. Parts, pads and nets match placement 0.2 in US 8, 9, 11, 12 and 13, so the ring 0.8 fit checks still apply.
- Layer 2 is one unbroken ground plane in every size.
- Rules: 0.075 mm traces and gaps, 0.1 mm holes in 0.25 mm pads.
- The boards are in `routing-trial/` (US 10) and `routing-trial-US08`, `-US09`, `-US11`, `-US12`, `-US13`.

## Not solved in any size
- **Radio:** no simulation. VBUS (and, on US 10 to 13, 1.8 V and the programming traces) runs beside the antenna's no-copper area. The matching parts must be tuned on a real ring, on a finger, in each size.
- **Flex maker:** must confirm the fine rules, vias in or touching solder pads, filled vias, the layer build and the bend radius.
- **Assembler:** must confirm the tight part spacing.
- **Power:** traces are mostly 0.2 mm wide with short 0.075 mm sections. Voltage drop, heat and charger noise were not analysed.
- **Routing differs per size.** Each board needs its own review and test.

An electronics designer must review the boards, and a lithium-cell specialist must check the battery side before a cell is connected. BT- is **not** the board GND.
