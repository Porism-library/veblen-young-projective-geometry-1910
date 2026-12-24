# ch5-figure-67 (Fig. 67): notes

- Measured by zooming in on every dot and label (upper left, lower left, middle right, the top of
  A², the dashes near R, and R/M₁). The paper is grey and blotchy, so `sample` and the overlay
  count a lot of paper as ink: the left strip x≈40–140 counts as solid, and blotches show up all over.
  So the 36% scan coverage tells you little. I judged the fit by eye from the zooms and from
  `redraw.png` next to the scan.
- p₀ is not quite horizontal in the scan: it falls from y≈95.2 at x=137 to y≈88.3 at x=1116.
  I drew it as it is, with P₀, R and M₁ placed on it.
- The text fixes which points are on which lines, and I used the same named point for each:
  - l runs through N, L, M, N₁, L₁, M₁.
  - K, L, P₀ are on one line, and so are P₀, K₁, L₁.
  - S, K, M, K₁ are on one line, and so are S, N, P₀.
  - K, N₁, R are on one line.
  - M is on P₀Q.
- L₁ is placed on l where l meets the line P₀K₁. That puts it about 1–3 units below the centre
  of the printed dot.
- S–N–P₀ and S–K–M–K₁ are drawn as polylines through the measured points. The printed lines
  bend by a unit or two at N and K, and the polylines keep that.
- From the zooms, both conics pass through Q, which agrees with the text ("no other points in
  common than P₀ and Q"):
  - A² is a closed oval through N, K, Q, N₁, K₁, tangent to p₀ at P₀.
  - B² is a single open arc. It starts at the upper right of Q (ending near (482,566)), comes
    down through Q and L, turns at P₀, and rises through L₁ to end near (768,438).
- The dashed line S–R does not end at R's centre: its dashes run into the top of R's open
  circle. I end it there, at (786.5,99.8). The dashes vary from about 13 to 20 units long along
  the line, with gaps of 10–12; I used `dash="16 11"`.
- Labels: the superscripts of A² and B² are worn and look like primes. The text reads A², B², so
  I used those. The subscript of P₀ is worn to a blob; the text reads P₀.
- I left out the caption "Fig. 67" printed under the drawing, because the book's figure caption
  carries it.
