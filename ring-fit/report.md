# Ring fit check, ring version 0.8

**Result: every pulse sensor U4 the maker allows now fits in the model, in all seven sizes.** The drawing (Analog Devices 21-100309 rev B) allows 1.3 to 1.5 mm in height and up to 3.0 x 4.4 mm in width and length. Version 0.7 only had room for the normal 1.4 mm height.

## What changed
- The strip sits 1.4 mm above the liner (0.7: 1.3 mm, 0.6: 1.2 mm), using free space behind it.
- The sensor pocket has the same size, but turned about 1 degree more, because the board keeps its length on a wider circle.
- The shell, the 0.5 mm window and the O-ring seat are the same. The seal test and sensor test pieces are still valid.
- The board was not changed.

## U4 gap to the window (model, with 0.05 mm of solder)
| Size | Normal sensor, 1.4 mm | Tallest sensor, 1.5 mm |
|---|---|---|
| US 7 | 0.17 mm | 0.07 mm |
| US 8 | 0.18 mm | 0.08 mm |
| US 9 | 0.18 mm | 0.08 mm |
| US 10 | 0.18 mm | 0.08 mm |
| US 11 | 0.18 mm | 0.09 mm |
| US 12 | 0.19 mm | 0.09 mm |
| US 13 | 0.19 mm | 0.09 mm |

## US 10, real parts from routed board 0.3
| Check | 0.6 | 0.7 | 0.8 |
|---|---|---|---|
| Crystal Y1 to liner | 0.18 mm | 0.28 mm | 0.38 mm |
| U5 to liner | 0.29 mm | 0.39 mm | 0.49 mm |
| Battery and TH1 joints to liner | 0.49 mm | 0.59 mm | 0.69 mm |
| Battery end to strip end | 0.83 mm | 1.11 mm | 1.39 mm |
| Battery end to pads | 0.99 mm | 1.25 mm | 1.51 mm |
| Closest part to the shell | 0.77 mm | 0.67 mm | 0.57 mm |
| Free space behind the strip | 0.55 mm | 0.45 mm | 0.35 mm |

## Checks on all seven sizes
- No collisions; thinnest liner wall 0.5 mm at the window; thinnest shell wall 1.18 mm.
- 35 files exported again; the 14 STL files are watertight.
- The 50 N squeeze estimate was not repeated, because the shell is identical.

## Still open
- With the tallest sensor, 0.07 to 0.09 mm is about the size of printing errors. Print the sensor test (`sensor-test/`) and measure the window before gluing.
- Real parts were placed only for US 10. Other sizes were checked with U4 and the rough chip blocks.
- The battery wires are only about 1.5 mm long. Plan flat tabs or folded wires with the cell maker. Cell order: + towards the back of the ring, - towards the front, 4.2 mm between centres.
- Keep wires, solder and TH1 out of the 0.5 mm outside the cell; that space is for swelling. Insulate the joints and the strip end.
- Do not move the strip out further without a new check: 0.35 mm is left behind it.
- Assumed: 0.05 mm of solder, parts other than U4 at the heights of their 3D models. Glue, printing errors and assembly were not simulated.
