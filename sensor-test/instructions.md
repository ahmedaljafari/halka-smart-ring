# Pulse sensor pocket test

A plain ring the size of the US 10 liner, with three sensor pockets. Only the pocket's width and length change. The window under each pocket is 0.50 mm, as in the real liner.

| Pocket | Size (mm) | Room per side, normal sensor | Room per side, largest sensor |
|---|---|---|---|
| A, the ring's current pocket | 3.3 x 4.7 | 0.20 | 0.15 |
| B | 3.4 x 4.8 | 0.25 | 0.20 |
| C | 3.5 x 4.9 | 0.30 | 0.25 |

Dummy sensors: two normal (2.9 x 4.3 x 1.4 mm) and one of the largest size the maker allows (3.0 x 4.4 x 1.5 mm, with a cut corner). Sizes are from Analog Devices drawing 21-100309 rev B.

## You need
- `pocket-ring.stl` and `dummy-sensors.stl`: about 0.7 g of resin plus supports
- Calipers that read 0.01 mm
- A smooth, straight pin 2 to 4 mm thick, such as the plain end of a drill bit
- Adhesive tape

## Print
1. Use the same SLA printer, resin, layer height and tilt you will use for the liner. Scale 100 %.
2. Put supports on one flat rim of the ring, not inside it and not in the pockets. Support the dummies on one short side.
3. Wear gloves and goggles while the resin is uncured. Wash the pockets well, because leftover resin in the corners makes them shallower. Dry and cure as the resin datasheet says.
4. Do not sand the pockets or the big faces of the dummies.

## Test
1. Measure each dummy's thickness, width and length, and the pin. Write them down.
2. Put a normal dummy in A. It should drop in without force and lie flat. Lift it out with tape. Repeat with the cut-corner dummy, then in B and C.
3. Put a dummy back in A. Lay the pin inside the ring, under the pocket and parallel to the finger.
4. Close the calipers gently over the pin and the dummy, as in `sensor-test.png`. This is M. Repeat three times and use the middle value.
5. **Window = M - pin - dummy.** Repeat for B and C.

## Read the result
For ring version 0.8: **Gap = 2.08 - window - sensor thickness.** Use 1.40 for a normal sensor and 1.50 for the tallest one. 2.08 mm is the room from skin side to strip, less 0.05 mm of solder and 0.07 mm for the curve.

| Measured window | Normal sensor (1.40) | Tallest sensor (1.50) |
|---|---|---|
| 0.45 mm | 0.23 mm gap | 0.13 mm gap |
| 0.50 mm | 0.18 mm gap | 0.08 mm gap |
| 0.55 mm | 0.13 mm gap | 0.03 mm gap |
| 0.60 mm | 0.08 mm gap | touches, 0.02 mm too tall |

- Gap of 0.05 mm or more: good.
- Gap of 0 to 0.05 mm: too tight to rely on.
- Below 0: the sensor would press on the strip or window.
- Window under 0.45 mm: too thin. Tell me before you print a liner.

## Limits
- This tests the pocket and the window, not the strip, solder or glue.
- It is US 10. The pocket is the same in the other sizes, but the curve differs slightly.
- It is a measuring piece, not for wearing.

## Send back
- The tightest pocket where both dummy sizes drop in and lie flat
- The window measured under A, B and C
- The thickness of your real sensor, if you have one
