# ch8-figure-86 (Fig. 86): notes

- Crop 1283 x 450. Two conics, each with three small open circles on it (A, B, C / A', B', C'),
  the two tangents at A and B (A' and B') meeting in a fourth open circle P (P'), and the chord
  A B (A' B') drawn through and a little beyond its ends. "Fig. 86" (small caps) is printed below the middle.
- Right half: background is clean, so `sample` gave the conic, the chord and both tangents
  cleanly; the centres of the circles come from a 5.7x zoom (P' = (1126.4, 86), B' = (1143, 295)).
- Left half: the scan's paper there is darker than the ink threshold, so `sample` returns
  full-column runs and the overlay is red all over that side. The left conic, lines and
  circles were measured from a 2.5x zoom instead (pixel to unit by hand), plus the few
  columns and rows that did sample clearly (the right and lower edges of the conic, x 490-610).
  The left-side match therefore cannot be judged from the overlay's red/blue; it was checked by
  eye against the zoom.
- Text: P is the pole of AB, so the lines through P are the tangents at A and B. The conics are
  drawn as closed splines that pass through the named points, with knots chosen so the curve
  runs along the tangent line at A, B, A', B'. They are traced shapes, not true ellipses.
- Circles: radius 7.5 at the centre of the stroke, stroke 4, as measured (outer diameter about 19 units). Lines are 4 units.
- Labels: italic capitals with primes; the subscript 1 on C_1^2 and the superscripts 2 are
  clear in the zoom. The label type is larger than PreFigure's default, so the labels are scaled up (2.2).
- Review round 1: the right side of C^2 (C down to B) and the left end of C_1^2 looked cornered.
  Re-traced both from a 6x zoom of the scan (C^2: (608,305), (605,269), (593,232), (570.5,196.5),
  (542,168), (506,142), (466,120)) and from `sample --rows` (C_1^2: leftmost (754,205); x = 759.8
  at y 170, 764 at 150, 771 at 270, 790 at 300), with knots spaced about 30-45 units apart so the
  spline turns evenly. Both splines now carry N="400" so they are sampled finely in the SVG.
  A true ellipse was tried by hand on C_1^2 and misses the printed lower side by up to 8 units,
  so the traced spline was kept.
- Not settled: the inner arc of the left conic between A and B (left of the chord) could only
  be traced from the zoom. It meets PA at A and should stay just to its right.
