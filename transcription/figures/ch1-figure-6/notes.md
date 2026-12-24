# ch1-figure-6 (Fig. 6, Theorem 5 case 1)

- The scan's paper is grey, darker than the overlay's ink threshold (210), so `./fig sample`
  read every column as one long run, and the overlay in `compare.png` is solid red: its 10% / 100%
  figures mean nothing. I could not set it up again with a lower `--ink`, because `init` needs
  python3. So every position comes from `./fig zoom` at 8 px/unit, and I checked the build
  by comparing the scan and redraw panels side by side, not through the overlay.
- Points measured as the centres of the open circles (radius about 8.5, stroke about 2.5–3):
  P (310.6,440.6), A' (207.8,264.8), R (295.6,239.8), B (393.1,316), B' (479.8,184),
  A (112.5,98.8). Lines are straight segments, about 3 units wide; their ends were zoomed:
  l (35.6,316)–(548,163.8); A'P (73.8,31.9)–(337.5,487.5); PB' (275,495.6)–(527.5,111.5);
  b (26.5,32)–(519.4,413.8).
- The text fixes the incidences: A on A'P, B on PB', R = b ∩ l. The engraving is off from exact
  collinearity by 1–2 units (the line through P and A passes about 1.5 below A'; the end of
  PB' below B' lies about 1.5 left of the line through P and B'). I drew each line as one
  straight segment through its points, and left those small offsets as they fall.
- The circle at P has a grey smudge inside; I read it as an open circle like the others,
  not a filled dot.
- Labels: a = l, b, P, A', R, B, B', all italic. The printed caption "Fig. 6" under the drawing
  is left out, because the book's figure element supplies the caption.
