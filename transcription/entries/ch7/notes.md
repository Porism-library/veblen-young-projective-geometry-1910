# Notes: Chapter VII, Coördinate systems in two- and three-dimensional forms

Entry `ch7`, printed pages 169-204, PDF 183-218. The chapter fills its pages exactly: it
begins at the top of PDF 183 under the heading CHAPTER VII and ends at the foot of PDF 218;
Chapter VIII begins on a new page (PDF 219).

## What was done

- Pass 1: read the OCR text (`./scan pagetext`) for all 36 pages, and wrote
  `manifest.md` (divisions, numbered items, figures with crop boxes).
- Figures 78-84 cropped with `./scan crop` (boxes in manifest.md). Each was checked by
  rendering the crop, and re-cropped where a sliver of the neighbouring text line showed.
  Widths are the drawing's share of the text block.
- Pass 2: wrote `source/entries/ch7.ptx`, section by section (§§ 60-72). The prose is
  from the OCR, checked against the close-ups. The mathematics is all read from the
  close-ups. Close-ups of the odd (recto) pages are cropped badly (some show only the
  left third of the page), so those pages were read from zooms of the whole page in two
  halves (`zoom/pNNNa.png`, `pNNNb.png`). Doubtful glyphs were zoomed one by one.
- Pass 3: `./scan validate` is clean, and every reference has its target. The displays
  were counted page by page against the scan, and every page agrees.
- `source/main.ptx` is unchanged: no new macros were needed. `\crossratio`, `\perspby{}`
  and `\barwedge` (the projectivity sign, as in ch5) cover the notation.

## Structure and numbering

- Sections §§ 60-72 are `section`s `ch7-sec-60` … `ch7-sec-72`, each with its
  `<!-- Original: § NN -->` comment, as ch4 and ch5 do. No division is renumbered
  beyond that book-wide pattern. **Renumbered divisions: none.**
- Theorems 1-12 and the duals 1′ (as Corollary 1′), 2′, 4′, 5′, 7′, 9′, 10′ are
  `theorem`s numbered by PreTeXt, with the printed number in the `Original` comment.
  Corollaries are `corollary` (`ch7-corollary-T-k`, `...prime`).
- Pairs of dual statements printed side by side in two columns (Definitions p. 174,
  Corollaries 1/1′ p. 174, Theorems 4/4′ and Corollaries 1/1′, 2/2′ p. 180, Theorems 5/5′
  p. 181, Theorems 7/7′ and Corollaries p. 186, Definitions and Theorems 9/9′ p. 193) are
  set one after the other, with a comment, as ch5 does.
- The joint proof of Theorems 4/4′ and of 5/5′ follows both columns, so it is a
  `proof ref=` the left-hand theorem. PreTeXt prints "Proof. (Theorem 7.x)".
- Displays numbered (1), (2), … restart in each section (and inside the proof in § 65),
  so they are hand-labelled with `\tag{n}`. Ids are `ch7-eq-SS-n`, `ch7-eq-65-proof-n`,
  and `ch7-eq-66-1b` for the second (1) of § 66 (p. 187). A label printed between lines of
  a several-line system is put on the nearest line, with a comment.
- Exercises at the end of a section are an `exercises` division. The single
  unnumbered EXERCISE of § 62 and § 66 uses the title "Exercise", as ch5 § 46 does.
  Starred exercises (*11 of § 70, *19 of § 72) keep the asterisk only in the comment,
  as ch4 does.
- The Example on p. 180-181 (PDF 194-195), printed in small type, is an `example`.

## Judgments a reviewer should check

1. **Theorems headed "THEOREM n. DEFINITION."** (Theorems 2, 2′, 10, 10′; PDF 190, 191,
   208, 210): set as `theorem` with the title "Definition". PreTeXt prints
   "Theorem 7.x (Definition)". Proposed convention below.
2. **Systems with a side condition** (Theorem 8 Cor. 1 and 2, PDF 204; Theorem 12
   Cor. 2, PDF 215): the determinant condition is printed to the right, centred on the
   two or three equations. I set this as one `md` with an `aligned` block followed by the
   determinant, not as `mrow`s, because one-row-per-line would put the condition beside a
   single equation. Each has a comment.
3. **Two-line display with the label between the lines** (§ 66 (2), § 69 (1), PDF 199,
   206): `mrow`s, with the tag on the first line. Four-line systems in § 71: tag on the
   second line. These are typographic placements, with comments.
4. **Exercise 8 of § 70** (PDF 213): printed on one line, the full width of the page. It
   is broken into two `mrow`s so that no terms are lost at the page edge (pitfalls).
5. **Text lines set as displays**: "the line [1, 0, 0] passes through the point
   (0, 1, 0), …" (PDF 193) and "as the plane [1, 0, 0, 0] the plane x₁ = 0, …" (PDF 210)
   are indented lines of words and formulas. They are `md` with `\text{}`. The sentence of
   the second list continues after the display, unindented, as the paragraph's text.
6. **"this equation becomes Cμλ + Dμ − Aλ − B = 0"** (PDF 197) and **"If n = 0, we have
   at once b₁ = 0."** (PDF 207): the formula is set far to the right of the words on the
   same line, in the display position. Treated as displays.
7. **"or"** between two displays (PDF 207, twice): printed flush left between them, so
   kept as paragraph text between two `md`s.
8. **Example lines** "The coördinates of the line A′B′ are [1, 0, 0]." and the next line
   (PDF 195): indented lines, set as separate `p`s inside the example.
9. **"in the Introduction, § 2"** (PDF 216) is an `xref` to `introduction-sec-2`.
   "System (2) on p. 6" (Ex. 11, PDF 217) links to `introduction-table-2`.
   "Ex. 3, p. 47" (PDF 210) links to `ch2-exercise-18-3`.
   "cf. p. 46" (Ex. 1 of § 63, PDF 193) points to an unnumbered footnote of ch2 (p. 46,
   PDF 60), which has no `xml:id`, so it is printed words with an XREF comment.
10. **References into Chapters VI and IX**, which are not transcribed yet: § 48, § 58,
    § 59 (Chap. VI), Theorem 13 and Theorem 13 Cor. 5 (Chap. VI), "§ 59, p. 166", and
    § 85 (Chap. IX). These are printed words with `<!-- XREF: ... -->`.
11. **Footnote spanning two pages** (§ 72, PDF 215-216): one `fn`, with a page comment
    inside it where it continues. Its italic part runs across the page break.
12. **Article and journal titles** in the footnote of p. 202 (PDF 216) are
    `articletitle` and `pubtitle`. "Mod. Anal. Geom." (Ex. 5, PDF 217) and "Annals of
    Mathematics" (Ex. 15, PDF 217-218) are `pubtitle`.

## Look-alikes settled on zooms (no question for a person)

- PDF 187: "the self-corresponding element *O*" is an italic capital O. "gives the origin
  0 which" is a roman zero, kept as printed, with a comment.
- PDF 190: "C has the coördinate 1/z" (the OCR read "-1/z"; the page has no minus).
- PDF 195: Theorem 5′ begins with a lower-case p, "p = [μ₂m₁ + …]".
- PDF 213, Ex. 8: λ₁a + λ₂b + λ₃c in each coördinate.
- PDF 216, footnote: the digits read as 8 by the OCR ("1 + 8 = 4", "4/8") are 3s in this
  bold face (compare "0, 1, 2, 3, 4" on the same line). The modulus is 5, not 6.
- PDF 212: Ex. 6 ends "μ = ρλ" (the OCR read "B = pr").

## Faint or broken marks (kept at their sensible reading, with comments)

- PDF 193, Theorem 3: "be satisfied". Only the b of "be" is clear; the e is broken.
- PDF 205: a speck before ∞ in "W = ∞_z".
- PDF 207: a speck in the left margin by the display −a₁/l − 1/m = 0.
- PDF 210, Theorem 10′: "[u₁, u₂, u₃, u₄]". The comma after u₂ has a speck over it that
  makes it look like a semicolon.
- PDF 213, § 71 (2), last line: the prime of A₄₄x₄′ is broken into two strokes, so it
  looks like a double prime. Read as one prime, since all the other terms are x′.
- PDF 216, footnote: "4/3 = 3". The equals sign has a dot over its upper bar, a speck.
- PDF 217, Ex. 15: a speck between "2" and "5" in "1 2 5 7 12 13 14".

## What looks wrong in the original (kept as printed)

- p. 181 (PDF 195), Theorem 5: "where A = (a₁ a₂, a₃)". There is no comma after a₁; checked on
  the zoom.
- PDF 193: "the points (0, −1, 1) (−1, 0, 1), and (−1, 1, 0)". There is no comma after
  the first point.
- PDF 200, Theorem 7′: the heading is printed "THEOREM 7.′", with the prime after the
  period. This is recorded in a comment only.
- PDF 211: "the plane (u₁, u₂, u₃, u₄)", with round brackets for plane coördinates where
  the chapter elsewhere uses square ones.
- PDF 213, § 71: "similar to those found in § 68 for the linear transformations in a
  plane". Linear transformations in a plane are § 67; § 68 is the next section, on
  collineations between two planes. Kept as § 68 (the xref goes to `ch7-sec-68`), with a
  comment.
- PDF 213, § 71 (2): the last line ends with a comma, not a period.
- PDF 218: "Annals of Mathematics, Vol. 11" is printed with an arabic 11, where the other
  references use roman volume numbers.

## Unreadable

Nothing.

## Conventions to add (proposed)

- A statement headed "THEOREM n. DEFINITION." is a `theorem` titled "Definition".
- A system of equations with a side condition printed to its right, centred on the
  lines, is one `md` holding `\begin{aligned}…\end{aligned} \qquad` condition.
- A label printed between two lines of a display goes on the first of them; on a
  four-line system, on the line nearest the label. Add a comment either way.
- In the text of a custom `xref`, a prime is written ′ (U+2032), as in "Theorem 5′". ch5
  already does this.
- A chain of perspectivities with the centre above the sign is written with
  `\perspby{X}`; the projectivity sign ⊼ is `\barwedge`.
