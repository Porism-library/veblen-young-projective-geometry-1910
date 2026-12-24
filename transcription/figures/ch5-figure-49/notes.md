# ch5-figure-49 (Fig. 49, point conic)

- The figure has a dashed oval with 9 marked points. Two of them are solid dots, the pencil centres: A at the right end (398.7,218.7) and B at the bottom (228.2,77.6). The other seven are small open circles. I measured every centre from zooms (`zoom/lower`, `right`, `left`, `top`) and from the grid.
- Each centre is joined by a line to each of the seven open points, so each pencil has 7 lines. **The scan has no line A–B**, although A–B is a line of both pencils in the text. I followed the print and left it out (checked in `zoom/right` and `zoom/lower`).
- The oval is a closed dashed spline. It passes through all 9 points, with one extra knot in each wide gap taken from an ellipse that fits the scan's dashes (centre about (231,196), semi-axes 170 and 118). The upper-left open point sits a few units inside a true ellipse, as printed. The dash pattern (about 7 on, 5.5 off, 3 thick) was read from the zooms, and its phase does not match the scan's dashes.
- The overlay is no use for this crop: the scan's grey paper is darker than the ink threshold, so everything shows red. I compared `redraw.png` with `grid.png` by eye at the same scale instead. I did not re-run setup with a lower `--ink`, because I may only write these two files.
- I left out the caption "FIG. 49" under the drawing, since the book supplies the figure number.
- The line widths (2.5) and dot sizes are estimates from blurred strokes.
