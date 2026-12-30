# Halka boards, placement 0.2 (US 8, 9, 11, 12, 13)

New copies that follow the US 10 layout (trial routing 0.3) and schematic 0.7. **No traces. Not for manufacture.**
The older boards in `placement/` and the routed US 10 board are unchanged. US 7 is still set aside.

## What changed
- Parts now sit in the US 10 order. The block from the sensor to the antenna moves as one piece, so the sensor stays where each ring size needs it.
- Added: battery pads (BT1), temperature sensor pads (TH1) and six programming pads (TP1 to TP6).
- The connector side and the board outline are the same as before in each size.
- The boards use the same 4-layer setting and rules as the US 10 trial.

| Size | Block shift from US 10 | Antenna to nearest connector-side pad | Programming pads |
|---|---|---|---|
| US 8 | -0.39 mm, antenna -1.38 mm | **1.80 mm** (was 0.81) | on the back |
| US 9 | -0.20 mm | 1.87 mm | on the back |
| US 10 (reference) | 0 | 2.88 mm | front |
| US 11 | +0.22 mm | 4.08 mm | front |
| US 12 | +0.42 mm | 5.14 mm | front |
| US 13 | +0.61 mm | 6.20 mm | front |

On US 8 the battery-end parts (U2, Q1, C6, R11, R12) also move 0.15 mm towards the battery pads, to give U4 room.

## US 8 antenna change
The antenna AE1 and C36 moved 0.99 mm away from the connector. R14 and C9 are packed closer to L5, and R15 and C15 moved below the antenna line to make room. The connector-side parts stay where they were, because moving them would bring their solder joints closer to the bend.

| US 8 | Before | After |
|---|---|---|
| Antenna to nearest connector-side pad | 0.81 mm | 1.80 mm |
| No-copper area to nearest connector-side pad | 0.31 mm | 1.30 mm |
| Antenna to crystal Y1 pads | 2.35 mm | 1.36 mm |
| Courtyard overlaps | 40 | 46 |
| Smallest pad gap between parts, different nets | 0.17 mm | 0.14 mm (R15 to C17) |

See `us8-antenna.png`. The earlier US 8 board is in `US08-before/`.

## Checks
| Check | Result |
|---|---|
| Pads and nets | same as the US 10 board in all five |
| Board outline | same as before in all five |
| KiCad rule check, copper | 0 errors in all five |
| Courtyard overlaps (US 10 has 40) | 46 / 39 / 37 / 36 / 37 for US 8 / 9 / 11 / 12 / 13 |
| Unconnected items | 154 each, expected without traces |
| Silkscreen warnings | 5 to 7 each, cosmetic |
| Smallest pad gap between parts | 0.14 mm (US 8); 0.17 mm (US 9); 0.10 mm between TP2 and TP3 (US 11, 12, 13), as on US 10 |
| Parts in the 0.8 ring | no collisions; U4 to liner 0.18 to 0.19 mm, closest part to shell 0.57 mm |

The ring check uses nominal part sizes plus 0.05 mm of solder. It does not cover the programming pads (flat copper) or the traces.

## Open points
1. **US 8 antenna.** The antenna is now 1.80 mm from the nearest connector-side pad, close to US 9 (1.87 mm) but still less than US 10 (2.88 mm). It is also nearer the crystal. The antenna matching values must be tuned on a real board in each size. No radio simulation was done in any size.
2. **US 8 and US 9 back pads.** The six programming pads sit behind the parts between U4 and U5. They need back-layer space when these sizes are routed, and must be used before the strip goes into the ring.
3. **Courtyard overlaps.** Parts are closer than standard assembly spacing, as on US 10. Ask the assembler.
4. **US 9 sensor.** C6 and R11 are 0.16 to 0.17 mm from U4, the tightest part gap of the five.
5. **Routing.** All sizes from US 8 to US 13 have now been routed as trials. See `routing-summary.md`.

An electronics designer must review the boards, and a lithium-cell specialist must check the battery side before a cell is connected. BT- is **not** the board GND.
