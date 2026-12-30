# Boards fitted to the 2.0 mm bend of ring 0.9 (US 8 to 13)

**Result: nothing except three straight traces and the ground plane now crosses the bend, and all six boards still route completely.** These are trial boards, not boards to order. The earlier boards are unchanged in `routing-trial/` and `routing-trial-US..`.

Picture: `bend-before-after.png`. Placement without traces: `placement-0.3/`.

## What moved
| | US 8 | US 9 | US 10 | US 11 | US 12 | US 13 |
|---|---|---|---|---|---|---|
| R1, R2 (mm, towards the antenna) | 0.54 | 0.33 | 0.07 | 0 | 0 | 0 |
| C1 | 0.45 | 0.24 | 0.03 | 0 | 0 | 0 |
| D1 | 0.44 | 0.23 | 0.02 | 0 | 0 | 0 |
| Board longer by, with the connector (mm) | 0.056 | 0.036 | 0.019 | 0.002 | -0.009 | -0.019 |

No other part moved. The whole board was routed again, so traces elsewhere differ from the earlier boards too.

## Results
| | US 8 | US 9 | US 10 | US 11 | US 12 | US 13 |
|---|---|---|---|---|---|---|
| Nets fully connected | 47/47 | 47/47 | 47/47 | 47/47 | 47/47 | 47/47 |
| Copper errors in KiCad | 0 | 0 | 0 | 0 | 0 | 0 |
| Differences from the schematic | 0 | 0 | 0 | 0 | 0 | 0 |
| Vias in the bend | 0 | 0 | 0 | 0 | 0 | 0 |
| Nearest pad to the bend (mm) | 0.30 | 0.30 | 0.30 | 0.47 | 0.69 | 0.91 |
| Nearest via edge to the bend (mm) | 0.31 | 0.32 | 0.59 | 0.32 | 0.42 | 0.64 |
| Antenna to nearest connector-side pad (mm) | **1.26** (was 1.80) | **1.54** (was 1.87) | 2.81 (was 2.88) | 4.08 | 5.14 | 6.20 |
| Vias | 144 | 146 | 151 | 145 | 145 | 161 |
| Courtyard overlaps (unchanged) | 46 | 39 | 40 | 37 | 36 | 37 |

- The traces in the bend are VBUS, CC1 and CC2. They run straight along the strip. No via sits within 0.45 mm of the rigid board edge.
- VBUS no longer runs across the bend to join C1 and D1. They now join outside the bend.
- Each board was compared with the ring 0.9 model using real part sizes: no collisions. R1, R2, C1 and D1 are at least 0.61 mm from the shell and 1.08 mm from the liner.

## Still open
- **Bend:** 2.0 mm is 8 times the strip thickness. No maker has confirmed it. The solid ground plane also crosses the bend and makes it stiffer; ask the maker if it should be a mesh there.
- **Stacked traces:** in the bend, two of the three traces lie directly above each other on different layers (CC1 and CC2 on US 8 and 9, VBUS and CC2 on US 10 to 13). Makers often prefer them side by side, because stacked traces make the bend stiffer. Ask the maker before changing it.
- **Radio:** on US 8 and US 9 the connector parts are closer to the antenna. This was not simulated. It must be tuned and measured on a real ring, on a finger.
- **Surge protection:** VBUS now reaches C1 before D1. An electronics designer should check this order.
- **US 7** has no board.
- Courtyard overlaps mean parts are closer than normal assembly spacing. The assembler must confirm this.

An electronics designer must review the boards, and a lithium-cell specialist must check the battery side before a cell is connected. BT- is **not** the board GND.
