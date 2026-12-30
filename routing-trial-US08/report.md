# US 8 trial routing, version 0.1

**Result: US 8, the tightest board, routes completely on 4 copper layers with the same rules as US 10.** This is a feasibility test, not a board to order.

| Item | US 10 (0.3) | US 8 (0.1) |
|---|---|---|
| Nets fully connected | 47 of 47 | 47 of 47 |
| Copper errors in KiCad's design check | 0 | 0 |
| Differences from schematic 0.7 | 0 | 0 |
| Signal and power traces, total | 420 mm | 386 mm |
| Vias (0.1 mm hole, 0.25 mm pad) | 150 | 144 |
| Antenna traces, total | 3.2 mm | 2.8 mm |
| Crystal traces, total | 4.5 mm, 2 vias | 4.5 mm, 2 vias |
| SDA trace length | 35.4 mm | 24.5 mm |
| Courtyard overlaps | 40 | 46 |
| Silkscreen warnings (cosmetic) | - | 7 |
| Narrowest trace / gap rule | 0.075 / 0.075 mm | 0.075 / 0.075 mm |

- Parts, pads and nets are identical to the US 8 placement 0.2 with the moved antenna, so its ring 0.8 fit check still applies. No part was moved for routing.
- Layer 2 is one unbroken ground plane. Antenna traces are on layer 1 with no vias.
- The six programming pads on the back are all connected.

## Not solved
- **Radio:** no simulation. The matching parts must be tuned on a real ring, on a finger. VBUS runs along the board edge beside the antenna's no-copper area.
- **Fine rules:** 0.075 mm traces and 0.1 mm holes, some in or touching solder pads. The flex maker must confirm these, the layer build, filled vias and bend radius.
- **Assembly:** 46 courtyard overlaps; the assembler must confirm the spacing.
- **Power traces:** mostly 0.2 mm wide, with short 0.075 mm sections (PMID is 63 % wide, SW 78 %, CELL_N 88 %). Voltage drop, heat and charger noise were not analysed.
- **Programming:** the pads are on the back, so the board must be programmed before it goes into the ring.
- The other sizes are covered in `routing-summary.md`.

An electronics designer must review the board, and a lithium-cell specialist must check the battery side before a cell is connected. BT- is **not** the board GND.

## Small correction
A wrong description and datasheet link on crystal Y1 (text only) was removed from the five placement 0.2 boards.
