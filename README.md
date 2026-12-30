# Halka: a smart ring concept

**Ahmed Aljafari**, Technical University of Cluj-Napoca

![The board bends into a ring and the shell closes over it](docs/halka.gif)

Halka is a design for a smart ring in US sizes 7 to 13. It has pulse, movement and skin temperature sensors, a Bluetooth processor, a sealed USB-C connector, and a flexible 4-layer board that bends around the finger.

**[Watch the one-minute video](video/halka-launch-60s.mp4)**

> **Status: design study, not a working product.** No board has been built and no electronics have been tested. Do not order the boards or connect a battery from these files. See [Safety](#safety).

## Where things stand

| Part | Version | State |
|---|---|---|
| Ring (liner and shell) | 0.9 | 3D models for 7 sizes, computer checks passed |
| Schematic | 0.7 | Drawn in KiCad |
| Boards | trial | US 8 to 13 fully routed, 47 of 47 nets. No US 7 board yet |
| Battery | specification | No cell chosen or tested |

Ring 0.9 has a wider 2.0 mm bend beside the connector. The newest US 8 to 11 boards are fitted to it: no parts or vias sit in the bend. US 12 and 13 have none there either, but keep their earlier routing, with some traces crossing the bend at an angle. No maker has confirmed the bend yet, and the antenna has not been simulated.

![Boards before and after fitting the bend](routing-bend-2.0/bend-before-after.png)

## What is in here

| Folder | Contents |
|---|---|
| [ring](ring/) | Ring 0.9: STEP and STL per size, with sources in `ring/source` |
| [kicad](kicad/) | Schematic, symbols, footprints and simple 3D part models |
| [routing-bend-2.0](routing-bend-2.0/) | **Newest routed trial boards, US 8 to 11**, for ring 0.9. [Report](routing-bend-2.0/report.md) |
| [placement-0.3](placement-0.3/) | Part placement for those boards. Earlier: [placement-0.2](placement-0.2/), [placement](placement/) |
| [routing-trial](routing-trial/) and `routing-trial-US..` | Earlier routed boards. Use US 12 and 13 from here; US 8 to 11 match ring 0.8. [Summary](routing-summary.md) |
| [pcb-3d](pcb-3d/) | 3D model of the US 10 board, before routing |
| [ring-fit](ring-fit/), [bend-study](bend-study/) | Fit checks and the bend study |
| [seal-test](seal-test/), [sensor-test](sensor-test/) | Small print tests, no electronics needed |
| [battery-spec](battery-spec/), [flex-maker](flex-maker/) | Draft specification and questions for makers |
| [video](video/) | Launch videos |
| [archive](archive/) | Older versions, for history only. Versions up to 0.5 have Romanian labels, and some 3D part links there may not load |

The boards open in KiCad 10. Keep the folder layout, because the boards load part models from `kicad/`.

## What is in the video

The board section shows the real routed US 10 trial layout, in its earlier version. The first scenes and the closing card are an earlier concept: their green board is decorative, and the gold skin contacts are no longer in the design.

## Safety

- An electronics designer must review the boards before anyone builds them.
- A lithium-cell specialist must check the battery side before a cell is connected. `BT-` is **not** the board ground.
- Strength figures are computer estimates for a glued ring. Never wear or load a ring that is not glued.
- Use only fully cured resin that is certified for skin contact.
- Halka is not a medical device.

## Licence

No licence has been chosen yet, so all rights are reserved.

---
Developed with the help of Claude Code.
