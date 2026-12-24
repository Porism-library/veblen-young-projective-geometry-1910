# ch1-figure-12 (Fig. 12, Theorem 9)

- `./fig sample` and the overlay's red are useless for this crop: the scan's paper is grey,
  darker than the ink threshold (210), so every column past x≈200 reads as one solid run and
  the overlay is red nearly everywhere. I could not change `scan_ink` (only diagram.xml and
  notes.md are writable). So I took every position from zooms at 8 px/unit and from grid.png,
  not from sampled runs. A reviewer should judge alignment by comparing redraw.png with
  grid.png (both 2 px/unit), not from the overlay's red. The overlay has no blue: every redraw
  line lies on (or near) scan ink.
- Measured: common left corner of alpha, pi and l at (14.3,352.3); alpha corners (85.5,539.8),
  (402.5,729.7); l ends at (349.1,574.1); pi corners (306.3,354.4), (605,574.1). Circles: A
  (180.6,558.8), B (189,468.1), M (433.1,510.6), Q (221.9,113.5), drawn as open circles of radius
  about 8.5 with the lines stopping at them, as printed.
- Line AB starts on alpha's upper edge (176.9,593.5) and is solid to just below B. It is
  dashed, with 4 dashes measured, from y≈441 to y≈357, then solid from pi's front edge through
  Q to (226.5,58.8). Below Q it leans slightly more than above, as printed.
- Line a: from (543.1,713.8), solid to just above M, then dashed with 3 dashes to y≈417.5. It
  is solid again from where it meets pi's right edge (≈376.6,404), through Q to (189.4,53.8).
  It crosses l's extension, pi's back edge, at about (468,574); this is drawn as a plain
  crossing with no dot.
- m runs from B through M to pi's right edge at about (544,529.5).
- The text fixes the incidences: B on l and m, M on a and m, Q on AB and a. All are used as
  shared named points.
- The labels are α, a, A, B, l (italic), M, m, π and Q, settled by zooming. They are scaled 1.6
  to approach the size of the book's bold type. The scan's π is an upright Greek pi; PreFigure
  sets an italic \pi.
- Left out: the printed caption "Fig. 12" at the bottom of the crop (about (308,31)). PreTeXt
  supplies its own figure caption, so drawing it would duplicate the caption. If the
  pipeline wants it, it is a single label.
