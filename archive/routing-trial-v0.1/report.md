# US 10 trial routing

**Result: the traces fit, on 4 copper layers with very fine rules.** This is a feasibility test, not a board to order.

| Item | Value |
|---|---|
| Layers | 1 signals and parts, 2 solid ground, 3 signals and power, 4 signals and power |
| Narrowest trace / gap rule | 0.075 mm / 0.075 mm |
| Power traces | 0.2 mm wherever there is room |
| Vias | 141, with 0.1 mm hole and 0.25 mm pad |
| Vias in or touching solder pads | 28, so they must be filled and capped |
| Unconnected pins between placed parts | 0 |

## Other rules tried (about 7 minutes each)

| Rules | Nets still clashing |
|---|---|
| 0.075 mm, 3 copper layers | 7 |
| 0.1 mm, 4 layers, 0.25 mm vias | 5 |
| 0.1 mm, 4 layers, 0.3 mm vias | 6 |

These failed with the current placement and this simple router. A better placement or an expert layout might still succeed.

## Not solved
- The battery, TH1 and the programming pads are not on the board, so their wires are not routed: battery + and -, TS, SWDIO, SWDCLK, NRESET, WAKE_N, and the 1.8 V and ground pads.
- The antenna traces are 14 mm in total and wander. They need a short, 50 ohm path designed for the real layer thicknesses.
- Charger inductor loops, supply noise, voltage drop, heat and bending life were not analysed.
- The 26 courtyard overlaps from the placement are still there.
- The flex maker must confirm the layer build, the fine rules, the filled vias and the bend radius.
