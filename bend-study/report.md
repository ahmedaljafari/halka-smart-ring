# Wider bend at the connector: study for all ring sizes

**Result: the tight bend can grow from about 1.2-1.5 mm to 2.0 mm inner radius in every size, with the outside of the ring unchanged.** **Applied on 30 December 2026 as ring 0.9**, in `ring/` and on the 3D page. The old version is in `ring-v0.8/`. The boards are unchanged and still match the 0.8 bend, so US 8, 9 and 10 need the part moves below before they fit 0.9.

**Done, 31 December 2026:** the parts and vias on US 8 to 11 were moved on copies, and US 12 and 13 were rerouted with straight traces in the bend. See `routing-bend-2.0/report.md`.

## What changes in the ring
- The strip leaves the rigid board with 0.3 mm flat, then a round 2.0 mm bend, then a straight ramp.
- The shell is hollowed a little on the inside, beside the connector. The front rim of the liner grows by the same amount, so its joint line on the front face moves slightly.

| Size | Inner wall moves at the shoulder (built) | Wall left there (calculated) | Bend angle | Bend length | Connector parts must move | Antenna gap then |
|---|---|---|---|---|---|---|
| US 7 | 1.15 mm | 1.5 mm | 63 deg | 2.3 mm | no board yet | - |
| US 8 | 0.95 mm | 1.6 mm | 60 deg | 2.2 mm | **0.54 mm** | **1.26 mm** (now 1.80) |
| US 9 | 0.80 mm | 1.6 mm | 57 deg | 2.1 mm | 0.33 mm | 1.54 mm (now 1.87) |
| US 10 | 0.65 mm | 1.6 mm | 55 deg | 2.0 mm | 0.07 mm | 2.81 mm (now 2.88) |
| US 11 | 0.50 mm | 1.6 mm | 52 deg | 1.9 mm | 0 | 4.08 mm |
| US 12 | 0.35 mm | 1.7 mm | 50 deg | 1.9 mm | 0 | 5.14 mm |
| US 13 | 0.25 mm | 1.7 mm | 48 deg | 1.8 mm | 0 | 6.20 mm |

**Correction, 30 December 2026: vias must move too.** The table counts parts only. For the same 0.3 mm distance, the vias of CC1 and CC2 must move about 0.85 mm on US 8, 0.64 mm on US 9 and 0.36 mm on US 10. US 8 also has one ground via in the bend. Nothing lies in the bend on US 11 to 13, but on US 11 the nearest via is 0.22 mm away and must move about 0.08 mm. This has not been routed, so the antenna gaps above are still estimates.

"Connector parts" are R1, R2, C1 and D1. They must stay 0.3 mm away from the bend, so on the small sizes they move towards the antenna. The boards also change length by -0.02 to +0.08 mm.

## Checks in the 3D model, all 7 sizes
- No collisions. Thinnest shell wall 1.178 mm, the same as now and in the same place, above the connector.
- Gap from the strip to the shell near the bend: the same as now.
- Outside size identical; the new shell lies fully inside the old one.
- 50 N squeeze estimate: all pass, target 2 and at most 0.4 mm. Smallest and largest sizes tested, shell and liner modelled as one glued body (US 8 to 12 not tested):

| | Lowest factor before | Lowest factor now | Bends before | Bends now |
|---|---|---|---|---|
| US 7, from the side | 2.31 | 2.34 | 0.207 mm | 0.209 mm |
| US 7, from the top | 2.52 | 2.71 | 0.166 mm | 0.168 mm |
| US 13, from the side | 2.40 | 2.41 | 0.294 mm | 0.294 mm |
| US 13, from the top | 2.25 | 2.29 | 0.235 mm | 0.234 mm |

  These are estimates for one brief load on a typical print. Differences this small mean "unchanged", not "stronger". "Before" is the earlier test of the same shell with the older liner.
- **The glue matters.** With an open 0.1 mm gap and no glue, the same estimate failed (US 7 and US 13; factor under 1, a rough figure). Never wear or load a ring that is not glued.
- The shell still slides on without touching (all seven sizes, quick mesh check in 13 steps).

## Is 2.0 mm enough?
Perhaps. At 0.25 mm thickness it is 8 times the thickness. One maker's public guide gives 6 to 10 times for a single bend, but at least 10 times for multilayer boards. So 2.0 mm is better than now, not proven.

## Other options
| Option | For | Against |
|---|---|---|
| 2.5 mm radius (10 times the thickness) | Meets that guide | US 8 antenna gap falls to about 0.7 mm; US 9 to 1.0 mm; US 7 wall falls to about 1.0 mm. Reasonable only from US 10 up. Calculated only, not built in 3D |
| Thinner bend with only 2 copper layers | Could allow a small radius with today's ring | Needs a maker who can do it, and new routing at the bend |

## Recommendation
Use 2.0 mm in all sizes as the new base, and ask the maker about it before changing any board (questions 1 to 3 in `flex-maker/flex-questions.pdf`, updated to 2.0 mm).

`model/` holds the three changed 3D source files. Picture: `bend-before-after.png`.
