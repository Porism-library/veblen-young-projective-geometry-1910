# ch1-figure-8 (Fig. 8, Theorem 5 case 2 (ii))

- The scan's paper is mid grey (darker than the ink threshold, 210), so `./fig sample` reads every
  column as one solid run, and the overlay in `compare.png` is red almost everywhere, with no
  blue. The overlay and the build's coverage figures (10% / 100%) tell us nothing for this figure. A re-init with
  `--ink 160` or so would fix it, but only `./fig` could be run here. All positions were read
  from `./fig zoom` crops (3 to 8 pixels per unit) and checked by eye against the scan, side by side, in `compare.png`.
- Measured circle centres: P (378.4,419.8), B (388.7,346.2), unlabelled a∩b (281.3,284.3),
  A (406.6,209.4), R (80,173.8), B′ (413.4,148.5), Q (517.6,141.3). Line ends: l (27.5,176.9)–(602.2,132.6);
  PB′ (370.1,489.5)–(424.4,48.4); b (30.6,144.4)–(556.8,438.8); a (120,381.8)–(591.2,94.9).
- The text fixes the incidences: R, B′, Q on l; P, B, A, B′ on one line; R, B and the unlabelled point on b;
  the unlabelled point, A, Q on a. The engraved lines are not quite straight through the measured
  circle centres (A is about 2.5 units above the straight a, and the slope of b changes between R and B), so each line is drawn as a
  polygon through its own measured circle centres and ends. The incidences hold by construction, and each line keeps
  the engraving's small bends.
- Small open circles: outer diameter about 21 units and inner about 13.5, drawn with radius 8.5 and stroke 3.5. Line stroke about 3.
- Labels are all italic: P, B, A, R, Q, B′ (B with a prime), l, a, b. The caption "FIG. 8" (small caps in the
  scan) is inside the crop and is set as plain "Fig. 8".
- The fragment at the very top edge near x≈341 (a descender from the text line above) is not part of the
  figure, so it is left out.
