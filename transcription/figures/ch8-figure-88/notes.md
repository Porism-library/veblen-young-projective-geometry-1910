# Fig. 88 — notes

- Figure is 1275 x 850 units. Points, line ends and label positions were read from zooms
  (left conic at 2.5 px/unit, right at 1.88, crossings at 8) and checked against `sample`.
- **Overlay caveat:** the scan's paper is darker than the ink threshold on the left
  (columns x≈40–160 read as solid ink all the way down), and blotchy around the left conic.
  So the left half of the overlay is mostly red and tells you little; the left figure was
  matched by eye against zooms. The 37% "scan ink covered" figure comes mostly from that
  paper, not from missing lines.
- Left: the six circled points are measured positions. The lines are AA', A'B, AB', A'C,
  AC', BC', B'C, and o (lower left to upper right). In the print, A'B∩AB', A'C∩AC' and
  BC'∩B'C fall on o, and so they do in the redraw. The conic is drawn as an exact sheared
  ellipse (x = 289.2 + 0.179·257.5 sin t + 189 cos t, y = 430.5 + 257.5 sin t), fitted to
  half-chords along rows. It passes within a few units of the six points, which are kept
  where they are printed rather than snapped onto the curve.
- Right: the six tangents are drawn through the measured circled intersections:
  a (P1,P4), a' (P2,P3), b (P2,P6), b' (P1,P5), c (P5,P3), c' (P4,P6). Following the text,
  the three joining lines P1–P2, P4–P3 and P5–P6 pass through O (the black dot), and they
  do so within about 3 units in the measurements. The conic is a fitted ellipse,
  centre (908,381), x half-width 213, shear −21, vertical half-height 119. Its upper right
  bulges about 6 units beyond this ellipse in the print. A closed spline traced through
  sampled points came out lumpy, so I kept the ellipse.
- The print breaks each tangent where its label (a, a', b, b', c, c') sits; the redraw
  breaks the lines too, with gaps measured from zooms. PreFigure's `clear-background` boxes
  were too big at this label scale (they cut the conic), so I didn't use them.
- Labels are italic as printed: A, B, C, C', B', A', o; a, a', b, b', c, c', O. They are
  set at scale 2.4 to match the print's size.
- Left out: the printed caption "Fig. 88" below the drawing, since the book supplies the
  caption.
- Line thickness is 3 and conic thickness 3.5, by eye. The scan strokes are about 3–4 units.
