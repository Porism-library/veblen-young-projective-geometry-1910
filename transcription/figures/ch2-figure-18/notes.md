# ch2-figure-18 (Fig. 18): notes

- Figure is 1300 x 725 units. I measured the points from zooms. `sample` and the overlay
  were mostly useless here: the scan's grey paper reads darker than the ink threshold, so
  the overlay is red over most of the right half. I checked alignment from the white
  upper-left part of the overlay, where no blue shows, and by comparing `redraw.png` with
  the scan by eye.
- Measured centres: P1 (51.5,114.5), P2 (758.4,115), P3 (636.4,351.9), P4 (677.4,477.5);
  D12 (562.4,~118), D13 (701,~377), D14 (596,~428), drawn as small upward triangles;
  quadrilateral vertices (black dots): top (625,701), right end of the bottom line (1223,114),
  p2∩p3 (787.7,541), p1∩p2 (651.6,400), p2∩p4 (584.8,330.9), p1∩p4 (660.9,305.5).
- Which line is which comes from the text (D12 on P1P2, D13 on P1P3, D14 on P1P4) plus
  checking collinearity. Each quadrangle side and each diagonal-triangle side runs on to a
  quadrilateral vertex: P1P4 to p2∩p3, P2P4 to the top, P1P2 to the right end, D12D14 to the
  top, D12D13 to p2∩p3, D14D13 to the right end. P1P3 ends at D13, P2P3 at D14, P3P4 at P4,
  and p1 ends at p1∩p4. All of these crossings match the scan to within about a line's width.
- P1P3 is drawn to (701,374.5), a little below the centre of the D13 triangle, because the
  printed line measures slightly lower than the line through the two point centres.
- p1, p2 and p4 are broken in the scan where their labels sit (p4 at the P3 label). I kept
  those gaps.
- I left out the caption "Fig. 18" printed inside the crop, because PreTeXt supplies the
  caption. I also left out two specks (one near (317,628), one right of the D13 label),
  which look like dirt on the scan.
- Labels are P_1–P_4, D_{12}, D_{13}, D_{14} and p_1–p_4. The subscripts in the scan are worn
  (the "4" of D14 and P4 looks like "t"); I read them from the text.
- Line thickness is 2.5 units. Open circles have radius 8 and black dots size 6, judged by eye.
