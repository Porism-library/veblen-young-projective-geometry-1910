# Notes: Chapter VI, Algebra of points and one-dimensional coördinate systems

Entry `ch6`, printed pp. 141-168, PDF 155-182. File: `source/entries/ch6.ptx`.
The chapter has the whole of its pages: it begins with its heading at the top of p. 141
and ends with Exercise 17 at the foot of p. 168. Chapter VII begins on p. 169 (PDF 183).

## What was done

- Pass 1: read the OCR text of all 28 pages (`./scan pagetext`) and every page on the
  image. The close-ups of several pages cut off a margin (the right edge on PDF 155, 157,
  159, 161, 163, 165; the left on 164, 166, 168). So pages 161, 163 and 167-182 were
  read from full-width zooms at 216-282 dpi, and the cut-off margins of 155, 157, 159
  and 165 from zooms of those margins. Manifest in `manifest.md`.
- Pass 2: the whole chapter in one file. §§ 48-59 are `section`s (`ch6-sec-48` ...
  `ch6-sec-59`). There are 16 theorems, 22 corollaries, 10 unnumbered definitions, 7
  figures and 17 exercises (an `exercises` division at the end of § 59). Prose comes from
  the OCR, checked against the images; all mathematics comes from the images.
- Figures 71-77 were cropped with `./scan crop` (boxes in the manifest), and each crop
  was checked by opening the PDF. Fig. 72 was cropped again, 5 pt lower, to drop a sliver
  of text above it.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure and markup decisions (please check)

- **Figures in footnotes (PDF 156, 159).** Fig. 72 is printed inside the footnote on
  "addition" (p. 142) and Fig. 75 inside the footnote on "multiplication" (p. 145).
  PreTeXt allows no figure in a footnote, so each figure is set in the section just
  after the paragraph it is printed beside (Fig. 72 after Theorem 1, Cor. 2; Fig. 75
  after Theorem 3, Cor. 2). A comment in each footnote names the figure, and the
  footnote text is unchanged ("the attached figure").
- **Display in a footnote (PDF 159).** The proportions P₀P₁/P₀P_y = P₀A/P₀Y = P₀P_x/P₀P_xy
  are printed as a display inside the multiplication footnote. A `fn` cannot hold an
  `md`, so it is an inline `<m>` with `\dfrac`, with a comment.
- **Figure placement.** Fig. 73 and Fig. 76 are printed in the middle of a proof. They
  are set right after the corollary they belong to, with a comment at the place in the
  proof. Fig. 74 is printed just above the heading of § 49 and is set after the
  definition in § 49.
- **"Proof (fig. 73)." / "Proof (fig. 76)." (PDF 157, 160).** These are `proof`s whose
  text starts "(fig. 73)." PreTeXt prints "Proof." before it, so the output reads
  "Proof. (fig. 73). Let ...". An `Original` comment records the printed form.
- **Proofs with no heading.** Where the book gives an argument without "Proof" ("This
  follows immediately from the definition ..."), the argument is plain paragraphs after
  the block, as the skill says.
- **Definition of a number system (PDF 163).** Conditions 1-3 are an `ol` with marker
  "1.". The indented paragraph after them ("The elements of a number system are called
  numbers; ... form a field.") is kept inside the definition, because it defines those
  terms.
- **Hand-labelled displays.** The book numbers displays (1), (2), ... afresh in each
  place, and labels three of them with Roman numerals. All are written with `\tag`, as
  ch10 and ch11 do: (I), (II) on p. 152 and (III) on p. 153 (`ch6-eq-I`, `-II`, `-III`);
  (1), (2) on p. 154 (`ch6-eq-54-1`, `-2`); (1), (2), (3) on p. 164 (`ch6-eq-58-1`, `-2`,
  `-3`). References to them are `xref text="custom"`. (I) and (II) are two displays
  with the word "or" between them in the prose, since the page prints "or" at the left
  margin before the label (II).
- **Multi-line labelled displays (PDF 178).** (1) in Theorem 15 and (3) on p. 164 are
  each a single `mrow` holding an `aligned`, with one `\tag`. On the page the label sits
  centred between the two lines.
- **Theorem 13, Cor. 3 (PDF 175).** The five cross ratios are printed in two columns:
  three on the left, and two on the right, set between the left-hand rows. They are
  transcribed as a two-column `array`.
- **Theorem 13, Cor. 2 (PDF 175).** From "R(x₁x₂, x₃x₄) = −1, for we have ..." onward
  the page prints the words upright, but PreTeXt sets the whole statement in italic.
  This is recorded in a comment.
- **"(A, E)" after a display inside a statement.** Kept in the statement's paragraph
  after the `md`. In Theorem 12 it is printed on the same line as the display.
- **Small type.** Four passages are printed in smaller type, and each is marked
  `<!-- Printed in small type. -->`: p. 144 (PDF 158) "The set of all projectivities
  ... Example 2, p. 70"; p. 147 (PDF 161) "The set of all projectivities ... Example 1,
  p. 69"; p. 161 (PDF 175) "That the cross ratio ... invariant"; pp. 162-163 (PDF
  176-177) "It is well to recall ... finite or infinite."

## Marks read from the image (check these)

- **p. 145 (PDF 159), Theorem 3, Cor. 1: possible misprint, kept as printed.** The
  page prints "P_∞P_x = P_x · P_∞ = P_x (P_x ≠ P₀)". The first product has no dot, and
  the right-hand member reads P_x at 600 dpi: its subscript has the shape of the x in
  the "(P_x" that follows, not of the ∞ just before it. The sense requires P_∞. It is
  transcribed P_x, with a comment. **A reviewer should look at this subscript**
  (`zoom/p159-cor1-end.png`, `zoom/p159-cor1.png`); if it is judged a worn ∞, it should
  read P_∞.
- **p. 145 (PDF 159), the same corollary, "P_x (≠ P_•)".** The subscript is worn to a
  blob. It is read as ∞, as the sense requires and as the width suggests, and a comment
  records this.
- **p. 160 (PDF 174), "H(P_∞P_½, P₀P₁)".** The subscript is a small ½, confirmed at
  450 dpi (`zoom/p174-H3.png`); it is written `P_{\frac{1}{2}}`.
- **p. 151 (PDF 165), "a, b, c, ⋯, l, k, ⋯, x, y, z, ⋯".** The OCR has "1, k". At
  600 dpi the letter is an italic l, not i, and it is kept as l (`zoom/p165-lk2.png`).
- **p. 147 (PDF 161), Theorem 5.** The page ends the display line with "(A, E,". The
  closing parenthesis is at the scan's edge and does not show, so "(A, E)" is written,
  with a comment.
- **p. 144 (PDF 158), footnote "Tó make fig. 71 ...".** The o carries a mark like an
  accent. This is a speck, so the word is read "To", with a comment.
- **p. 154 (PDF 168), "π² = 1".** The 1 is printed in bold (the identity). It is
  written `\mathbf{1}`, with a comment.
- **p. 155 (PDF 169), "the types (I) and (II)".** The numerals are printed in italic
  here, so they are written `(<m>I</m>)` and `(<m>II</m>)` inside the xrefs, with a
  comment.
- **p. 158 (PDF 172).** The reference is "Theorem 2, Chap. III" (the OCR read "Chap.
  II"). Checked on the image.

## What looks wrong in the original (kept as printed)

- The p. 145 corollary above (P_x where P_∞ is meant, and the missing dot).
- Nothing else was found. On p. 165 (PDF 179), Notes and Corrections (p. 344) says that
  the point (−1, 1) is an exception to the condition x₁ + x₂ = 1. The text is
  transcribed as printed, with a comment.

## References

- References to whole chapters are `xref`s ("Chap. IV" → `ch4`).
- References into other entries are written as printed and followed by
  `<!-- XREF: target-id -->`, as rule 4 and the conventions require, even where the
  target entry has already been transcribed. The targets are: ch2-theorem-3,
  ch2-corollary-3 (p. 50), ch2-definition-quadrangular-set (p. 49), ch3-definition-throw
  (p. 60), ch3-definition-group (p. 66), ch3-example-1 (p. 69), ch3-example-2 (p. 70),
  ch3-theorem-2, ch3-corollary-9-3, ch4-corollary-1, ch4-corollary-5-2, ch4-theorem-9,
  -14, -17, -20, -21 and -27, introduction-sec-2, and the Introduction's pages 6 and 8
  (PDF 20, 22). A later pass could turn these into `xref`s.
- Page references inside the chapter are `xref`s with the printed words as their text:
  "p. 149" → the definition of a number system; "p. 141" (footnote on p. 158) → the von
  Staudt footnote, `ch6-fn-von-staudt`; "pp. 152, 153" → the displays (I) and (III).
- "§ 3, Vol. II" is left as plain text, since it refers to another volume.

## Conventions to add

- **Perspectivity sign.** This chapter uses the book macros `\perspby{X}` (with the
  centre above) and `\persp`, as ch3 does. ch4 writes `\doublebarwedge` instead. The
  book should settle on one.
- **Projectivity sign.** `\barwedge`, as in ch4.
- **Sans-serif capitals.** The sans-serif capitals are `\mathsf`: number system
  `\mathsf{N}`, throw `\mathsf{T}(AB,\, CD)`, net of rationality `\mathsf{R}(P_0P_1P_\infty)`,
  and also Q and H, as in ch4. The cross ratio is `\crossratio`.
- **Identity transformation.** A bold 1 for the identity transformation is written
  `\mathbf{1}`.
- **Displays labelled afresh in each section.** These are hand-labelled with `\tag`,
  including Roman labels (`\tag{I}`), as ch10 and ch11 do.

## Renumbered divisions

PreTeXt numbers the sections by chapter, so §§ 48-59 print as 6.1-6.12, as in the
other chapters. Every reference to one of these sections in this chapter is an `xref`:

| printed | PreTeXt | xml:id |
|---|---|---|
| § 48 | 6.1 | ch6-sec-48 |
| § 49 | 6.2 | ch6-sec-49 |
| § 50 | 6.3 | ch6-sec-50 |
| § 51 | 6.4 | ch6-sec-51 |
| § 52 | 6.5 | ch6-sec-52 |
| § 53 | 6.6 | ch6-sec-53 |
| § 54 | 6.7 | ch6-sec-54 |
| § 55 | 6.8 | ch6-sec-55 |
| § 56 | 6.9 | ch6-sec-56 |
| § 57 | 6.10 | ch6-sec-57 |
| § 58 | 6.11 | ch6-sec-58 |
| § 59 | 6.12 | ch6-sec-59 |

Theorems and corollaries carry PreTeXt's chapter-prefixed numbers. Each one keeps its
printed label in an `Original` comment.

## Not done

HTML and PDF builds, which are left to the worker and the reviewer, as the job
instructs. The figure crops are scans and have not been redrawn.
