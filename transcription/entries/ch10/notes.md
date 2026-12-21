# Notes: Chapter X (ch10), printed pp. 262–297, PDF 276–311

## What was done

- Pass 1: read the OCR of PDF 276–311 and every page image. Wrote `manifest.md`.
  The close-ups of the odd (recto) pages are cut off on the right; some are cut to half the width (277).
  Every odd page was therefore read from two full-width zooms (`zoom/pNNNa.png`, `pNNNb.png`) instead.
- Pass 2: transcribed the whole chapter into `source/entries/ch10.ptx`, from the heading CHAPTER X to the end of the exercises of § 102 (foot of PDF 311).
  Prose comes from the OCR, checked line by line against the images. Mathematics comes from the images.
  Glyphs in doubt were zoomed at 600 dpi.
- Figures 99–107 were cropped with `./scan crop` into `assets/ch10-figure-99` … `-107` (.pdf, .svg). Each crop was checked by rendering the same box with `./scan zoom`.
- Added one macro to `source/main.ptx`: `\crossratio`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays were counted page by page against the scan, and all are present.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 93 | Section 10.1 | ch10-sec-93 |
| § 94 | Section 10.2 | ch10-sec-94 |
| § 95 | Section 10.3 | ch10-sec-95 |
| § 96 | Section 10.4 | ch10-sec-96 |
| § 97 | Section 10.5 | ch10-sec-97 |
| § 98 | Section 10.6 | ch10-sec-98 |
| § 99 | Section 10.7 | ch10-sec-99 |
| § 100 | Section 10.8 | ch10-sec-100 |
| § 101 | Section 10.9 | ch10-sec-101 |
| § 102 | Section 10.10 | ch10-sec-102 |

The sections follow the Introduction's pattern (`introduction-sec-N`): the id carries the printed § number.
In this entry, references to § 94 and § 96 are `xref`s with `text="custom"` and the printed "§ 94" / "§ 96".
Theorems are renumbered by PreTeXt (chapter-prefixed, on the shared block counter). References to them are plain `xref`s, and the printed number is in each `Original` comment.

## References into other entries (left as printed with `<!-- XREF -->`)

- Theorem 18, Cor., Chap. V (PDF 277, 297).
- Theorem 18, Chap. IV (PDF 278, twice).
- Theorem 8, Chapter VII (PDF 280).
- Equations (1), (2), (3) of § 67 (PDF 283, 285): `ch7-sec-67`.
- § 40, Chap. IV: `ch4-sec-40`.
- § 89: `ch9-sec-89`.
- § 83: `ch9-sec-83`.
- § 47, Chap. V: `ch5-sec-47`.
- Theorem 9, Chap. VIII.
- Theorems 13–18, Chap. V.
- Page references: "Ex., p. 187" (PDF 201), "Ex. 13, p. 125" (PDF 139), "Ex. 3, p. 136" (PDF 150), "Ex. 31, p. 140" (PDF 154).
- The chapter footnote's "the exercise at the end of the last chapter" (ch9).

The ids `chN-sec-M` are guesses that follow the Introduction's pattern.

Page references inside this entry are `xref`s with the printed words:
- "cf. p. 263" goes to the definition of polarity.
- "cf. Ex. 5, p. 276" goes to Exercise 5 of § 96.
- "p. 289, footnote" goes to `ch10-fn-pencil-type-1`.

## Conventions to add

1. **Display labels that restart in each section** (§ 94 (1)–(5), § 96 (1)–(3), …) are hand-labelled with `\tag{N}`, not `number="yes"`.
   This keeps the printed numbers, which the text cites as "(1) of § 94". References are `xref text="custom"`.
   An `md` holding `mrow`s cannot carry an `xml:id` (schema), so the id and the `\tag` go on the row where the label is printed (the middle row for the 3-line systems).
2. **Non-numeric labels** of displays (the correlation forms I, II, IV, p. 281) are `\tag*{\textit{I}}` (no parentheses, as printed).
3. **Cross ratio** (barred black-letter R) is `\crossratio`, defined as `\mathcal{R}`. A choice of glyph: the macro can be redefined book-wide.
4. **Projectivity sign** ⊼ is `\barwedge`.
5. **Roman-letter transformations** (T, P for a polarity, I for an involution) are `\mathrm{}`. Bold matrices **A**, **B** are `\mathbf{}`. Propositions K_2, K_3 and H_0 are `\mathrm{K}_2` etc.
6. **Small type** (remarks and historical notes set in smaller type, not footnotes) is a plain `p` preceded by `<!-- Printed in small type. -->` (PDF 281, 300).
7. **Italic run-in heads that are not block names** ("Type I.", "Type IV, Homology.", "Type V, Elation.") stay words of the paragraph, in `<em>`.
   A `paragraphs` division was not used, because Theorems 12–16 fall inside these runs.
8. **Type numerals** printed in italic in the prose ("Type *IV*") are `<em>IV</em>`. Inside theorem statements (all italic) they are plain text.
9. **"EXERCISES" / "EXERCISE"** headings become an `exercises` division titled "Exercises" / "Exercise". The single unnumbered exercise of § 95 is an `exercise`, which PreTeXt will number 1.
10. **Footnote on a heading** (CHAPTER X*, EXERCISES* of § 97, § 102's title*) hangs on the first word of the text that follows, with a comment.
11. **The ≠ sign** (the old form, = with a slanted stroke) is `\neq`.

## Judgments a reviewer should check

- PDF 276: the chapter heading's footnote is placed on the first word "A" of the definition of correlation.
- PDF 279: Fig. 99's crop includes the printed label "Fig. 99", which lies between the lower ends of the lines through C. Cutting it out would cut the lines.
- PDF 281: υ (upsilon) in display (4), "υx_1' = …". It follows ρ, σ, τ in display (1)–(3), and the glyph is round-bottomed. It could be read as italic v.
- PDF 281, 300: the passages "It is perhaps well to emphasize …" and "The oldest definition of conics …" are in small type and kept as ordinary paragraphs with a comment.
- PDF 283: the italic sentence "The determinant of the product of two matrices …" is set as an unnumbered `theorem` (standing rule).
- PDF 286: "Proposition K_3" (subscript 3, zoomed at 600 dpi). The other places (PDF 293, 294, 300) print K_2. Both are kept as printed: K_3 is used for a cubic, K_2 for a quadratic.
- PDF 286: "Bôcher": the circumflex is printed (zoomed).
- PDF 290, Ex. 3: "Exs. 1 and 2": the 1 is worn and looks like a dotless i. Read as 1 (comment in source).
- PDF 292, Ex. 21: the coefficient in "(αt² + 2βt)" and "2αs_1t" is read as Greek α. On the 600-dpi zoom it is rounder than the italic a of a_1, a_2 in the same determinants.
- PDF 292, Ex. 21: the Type III forms are set as one `md` of two rows (x′ and y′), as printed one above the other.
- PDF 295: the three correlation forms I, II, IV are set as one `md` of nine rows, with the labels as `\tag*` on the middle row of each form.
- PDF 303: "pole ot the line b": the zoom shows o and t; kept as printed with a comment. It may be a broken f.
- PDF 306: "Hence B may be written": B printed without exponent; kept.
- PDF 306: "a pencil of conics of Type IV according to …": no period after IV (zoomed).
- PDF 306: display (8) is printed a second time with the label (8). It is tagged (8) without an id.
- PDF 307, Ex. 2: "points": the t is broken on the page; read as "points" (comment).
- PDF 310, Ex. 7: "drawn from.a given point": a speck between the words; read as "from a".
- PDF 311, Ex. 13: "configuratior ?": the final n is damaged; read as "configuration?" (the space before ? is typographic).
- PDF 309: the italic problem "To find the double points …" with its "Solution." is a `problem` with `statement` and `solution`. Figs. 105–107 follow the problem block rather than sitting inside the solution.
- PDF 277 and elsewhere: "i.e.", "viz." are kept roman, as printed.

## What looks wrong in the original (kept as printed)

- PDF 290, Ex. 2: "the matrice" (no s), zoomed.
- PDF 303: "ot" for "of", zoomed.
- PDF 306: "B" for "B²", zoomed.

## Not done here

No HTML or PDF build (left to the worker and reviewer). The figure descriptions were written from the crops. The crops' SVGs were not viewed in a browser.
