# Fig. 53 (ch5-figure-53)

- The figure is 1292 x 654 units. I took the points from zooms: A (140.6,353.1), B (706.9,507.4), C (1066.5,603),
  P1 (842.9,443.1), P2 (1051.4,336), P3 (1035.9,107), P4 (832.6,163.1), P5 (754.8,377.6).
  The line ends and the label positions also come from zooms.
- The scan's paper gets darker towards the right (from about x = 1000), so `sample` reads
  every column there as ink and the overlay is red all over that part. I measured the right
  half (C, P2, P3, the conic's right side, the p1 label) by zooming only, and checked it by
  eye against redraw.png, not against the overlay.
- The text fixes which points lie on which lines: A = p1(P3P4), B = (P1P2)(P4P5),
  C = (P2P3)(P5P1), and A, B, C lie on the dashed line. The measured points agree with
  this to within a few units. I drew each line between its measured ends and did not force
  it through the named points.
- Measured this way, the tangent p1 is a little steeper between A and P1 than beyond P1,
  and P1P2 changes slope slightly at P1. Each is drawn as one straight segment, so it may be
  off by about 3 units at its far end.
- The conic is a closed dashed spline through P1 to P5, with knots traced from a 4x zoom, about 30 to 40 units apart.
  The ABC line has longer dashes (20/10) than the conic (9/6).
- The labels' subscripts are worn (P_2 and P_4 especially). I read them as the text has them.
  The labels are italic in a different, lighter type than the scan's.
- I left out the caption "Fig. 53" (the book's caption supplies it) and the stray piece of
  page text at the top left.
