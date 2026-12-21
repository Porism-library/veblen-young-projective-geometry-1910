# Notes: Preface (printed pp. iii-vi, PDF 7-10)

## What was done
- Text from `./scan pagetext 7 10`, read line by line against the close-ups (PDF 7, 9) and
  zooms (`zoom/p8a.png`, `zoom/p8b.png` for PDF 8, whose close-up showed only part of the
  page; `zoom/p9r.png` for the right edge of PDF 9).
- Page comments: iii (PDF 7), iv (PDF 8), v (PDF 9), and a comment that vi (PDF 10) is blank.
- No mathematics, displays, figures or footnotes on these pages (display count: 0 on each
  page, 0 in the file).
- `./scan validate`: clean; every reference has its target.

## OCR errors corrected from the image
- PDF 8: "ete." → "etc."; "yolume" → "volume"; "conventional «in" → "conventional in" (a
  speck, nothing printed); spaced quotes "“ general projective geometry ”" → `<q>`.
- PDF 9: "Borger" → "Börger" (the umlaut is clear on the zoom); ". used." → "used." (a
  margin speck); "ovr" → "our" (the u is worn on the page, see below); "0. VEBLEN" →
  "O. VEBLEN"; "ON;" → "O.V." (zoom `p9r.png`); "Vv" is the page number v.

## Judgments for the reviewer
- **Signatures** (PDF 9): set as a two-column layout `tabular` (names flush right, date at
  left below them), since PreTeXt's `preface` has no signature element. The names are
  printed in capitals of a reduced size ("O. VEBLEN", "J. W. YOUNG"); kept in capitals as
  printed. The dates "August, 1910" and "August, 1916" are bold in the print; set plain
  (typography).
- **"our"** (PDF 9, line "Ginn and Company our"): the u is worn and shows as "ou:"; read as
  "our", with a comment in the source. Does not change the sense.
- **References to other entries** follow conventions.md ("References into placeholder
  entries"): "Chapter VIII<!-- XREF: ch8 -->" (PDF 8), "Chapter VI<!-- XREF: ch6 -->"
  (PDF 8), and "(p. 343<!-- XREF: page 343 (PDF 357), notes-and-corrections -->)" (PDF 9).
  When those entries are transcribed, these can become `xref`s (the page reference with
  `text="custom"`).
- **Quotation with period inside**: "general projective geometry." (PDF 7) prints the
  period inside the closing quotes; kept inside `<q>`.
- **Line-end hyphens joined**: lay-ing, uni-versities, sec-ond, elemen-tary (twice),
  vol-ume, pro-jective, proper-ties, them-selves, postu-lational, condi-tioned, be-tween,
  Pro-fessor, stu-dents, typo-graphical, in-tended. "upper-class" is hyphenated mid-line
  and kept.
- The dash "continuity, — a study" (PDF 7) is `<mdash/>`; the word "on" (PDF 9) is italic,
  `<em>`.

## What looks wrong in the original
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- Signature blocks at the end of a preface: a layout `tabular` (no `xml:id`, which the
  schema refuses there), names as printed, date in a row of its own at the left.
