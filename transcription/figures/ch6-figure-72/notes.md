# ch6-figure-72 (Fig. 72) — notes

- The paper of the crop gets darker toward the right, and above about x = 280 it is darker than
  the ink threshold. So `./fig sample` there returns runs hundreds of units long, and the
  overlay in `compare.png` is solid red on the right half. That red is paper, not missing
  ink. I could not set the figure up again with a lower `--ink`, so I took the positions on
  the right from zooms (`zoom/bottom.png`, `zoom/upper.png`, `zoom/brace*.png`) and from
  `grid.png`. On the clean left side the overlay is black, and there is no blue anywhere.
- I measured these points as the centres of the small circles: P0 (97.2,115.3), Py (249,114.4),
  Px (329,114), Px+y (491.5,113), A (236.4,251.4) and Y (390.3,251.4). Line l falls slightly
  to the right (from y 115.6 to 112.6); l∞ is nearly level (from 252 to 250.7). I kept both
  tilts. The circles have an outer radius of about 7.5 units (radius 6 with a 3-unit stroke).
- The four slanted lines go from circle centre to circle centre and then on to their measured
  free ends. The line falling from (170,346) to Px passes about 2 units below the centre of
  A, as in the engraving. I did not force it through A.
- I traced the three braces (X, A′, P∞) from 8× zooms, each drawn as two splines meeting at
  the point of the brace.
- I zoomed in on each label. The subscripts on the bottom line read 0, y, x and x+y. The text's
  x looks like a z in this typeface, and I set it as x, as the text has it. A′ has a prime,
  l₀ has the subscript 0, and l∞ and P∞ have ∞.
- I left out the printed caption "Fig. 72" below the drawing, since the PreTeXt figure
  carries its own caption. The reviewer may want it back.
