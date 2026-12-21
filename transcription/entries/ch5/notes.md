# Notes: Chapter V, Conic sections (ch5)

PDF 123-154, printed pp. 109-140. Written to `source/entries/ch5.ptx`; figures
`assets/ch5-figure-49` ... `-70` (.pdf, .svg). `./scan validate`: clean, every reference
has its target. No macro added to `main.ptx`.

## What was done

- Pass 1: OCR of all 32 pages read; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line on the image; all mathematics read from
  the image. **The supplied close-ups of the odd pages (and of PDF 132) are cut off at the
  right-hand side**, so every page from PDF 125 on was read from my own 250-dpi zooms in
  three bands (`zoom/oNNNa|b|c.png`), with 400-600 dpi zooms where a subscript or sign was
  in doubt (`zoom/z*.png`, `zoom/d*.png`, `zoom/f*.png`).
- Counts on the page and in the file agree: 16 displays, 22 figures (49-70), 14 footnotes,
  89 exercises (3 + 1 + 14 + 17 + 1 + 2 + 1 + 7 + 2 + 7 + 34 miscellaneous).
- Pass 3: `./scan validate` clean.

## Structure decisions (for the reviewer)

- Chapter-heading footnote * hung on the first word of the § 41 Definition (as ch10 does).
- Footnote * on the heading PASCAL'S THEOREM hung on the first word of Theorem 3's
  statement (PDF 125).
- Dual statements set in two columns (Thms 13/13', 14/14', 15/15', 22/22', 23/23', 26/26',
  their corollaries, the definitions of polar/pole and of the pencils/ranges of Types I,
  II, III) are one after the other, with a comment, as ch3 does; the two-column pair of
  plain paragraphs on PDF 149 ("The pencil is determined ..." / "The range is
  determined ...") is a `sidebyside` of two `p`, per the conventions.
- The proofs of Theorems 13, 14 and 15 follow both columns of the dual pair, so they are
  `proof` elements standing apart with `@ref` to the unprimed theorem.
- Exercise groups in the middle of a section are inline `exercise` elements, as ch2 does:
  the single EXERCISE on p. 112 and p. 126 (titled "Exercise"), EXERCISES 1-7 on p. 131
  and 1-2 on p. 135. End-of-section groups are `exercises` divisions. MISCELLANEOUS
  EXERCISES is a chapter-level `exercises` after § 47 (printed under § 47's running head).
- The unnumbered restatement "BRIANCHON'S THEOREM" on p. 118 is a `theorem` (it gets a
  PreTeXt number the original does not print), per the standing rule.
- The Lemma on p. 132 is a `lemma`; it gets a number.
- Small-type passages (pp. 110, 113, 126, 127, 128 ×2) are plain paragraphs with the
  comment "Printed in small type." as in ch3/ch10. The fine print on p. 110 has the id
  `ch5-p-line-meeting-conic-once`, target of "page 110" in the footnote on p. 113.
- The footnote * on the paragraph beginning "The pencils and ranges ..." (p. 131) is
  printed before the paragraph's first word; it is hung after "The".
- Italic roman numerals of Types in the small-type exercises are `<em>I</em>` etc.; in the
  italic definitions and theorem statements they are plain words of the italic text.

## Renumbered divisions

Sections § 41-§ 47 become 5.1-5.7 (ids ch5-sec-41 ... ch5-sec-47); every reference to
them is an `xref` with the printed "§ n" as custom text.

## Footnote marks printed twice

- † at the end of Theorem 3 and again at the end of Theorem 3' (PDF 125), one footnote
  (Pascal line / Brianchon point): attached to Theorem 3; the second mark is a comment.
- * at the end of Misc. Ex. 22 and again at the end of Ex. 24 (PDF 153), one footnote
  naming both exercises: attached to Ex. 22; the second mark is a comment.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 135, Definition of the pole: "the pole is defined as the point of contact of *P*."
  Capital italic P where the sense calls for the line p.
- PDF 135, proof of Thm 14: "Theorem 14' is the plane dual of Theorem 14" with no final
  period.
- PDF 148, Definition of a range of Type III: "no line on *P* except p_0", P with no
  subscript where P_0 is meant.
- PDF 148, end of the proof of Cor. 2 of Thm 25: "Hence Q(MNL, M_1N_1L_1)" is printed with
  an italic serif Q, whereas the quadrangular set is a sans-serif Q everywhere else
  (e.g. PDF 147, two lines above). Kept as italic `Q`; **reviewer: decide whether the
  book's convention should make this `\mathsf{Q}`** (the meaning is the quadrangular set).

## Readings a reviewer should check

- Subscript 3 versus 8: this font's small 3 looks like 8 (PDF 128-132, 134, 141, 152).
  Read as 3 everywhere (only P_1 ... P_6 exist in each context), e.g. P_3 in
  "P_1[P] ⊼ P_3[P] ⩞ [Q]" (PDF 132) and in the three hexagons of Misc. Ex. 19 (PDF 152).
- PDF 131, display: a speck above and between p_2 and p_3 in "P_2(p_2p_3)" is not a prime.
- PDF 132 and 137: the relation signs were read on 600-dpi zooms: single bar over ∧ =
  projectivity (`\barwedge`), double bar over ∧ = perspectivity (`\persp`), with p_1p_3
  above it in "[Q] \perspby{p_1p_3} p_2[p]".
- PDF 132: "and, by Theorem 11," stands on the line of the third display, to its left; it
  is set as text before the display.
- PDF 145, Ex. 7: "(i.e. of Type IV)" — the V is worn (OCR "JJ'"); IV is the type of a
  homology in Chap. IV's classification. Corollary of Thm 24: "general" with a damaged a.
- PDF 148 footnote: "(Theorem 16, Chap. VIII)" — the OCR read "VI"; the page prints VIII.
- PDF 153, Misc. Ex. 25: second set "A, B, C, H, K" (OCR "4, B, C").
- "Menæchmus" (PDF 140) is printed with the æ ligature; "350 B.C." in small capitals is
  written "B.C.".
- PDF 141: the reader's pencil circles the § 46 heading and underlines Theorem 19; the
  struck-through look of "in two points, the latter are a pair in the" is the pencil, not
  print. Not transcribed.

## References into other entries (left as printed with XREF comments)

Chap. III Thm 9; Chap. IV Thms 6, 17, 21 (and corollary), 23, 23 Cor., 28, 28 Cor.;
"p. 84, Ex. 7" (PDF 98); "Ex. 8, p. 105" (PDF 119); Chap. VIII Thm 16; Chap. XI (the
regulus). § 18, Chap. II is an `xref` to `ch2-sec-18`, which exists.

## Conventions to add

- Projectivity sign ⊼ is `\barwedge` (already the practice in ch3; not yet in
  conventions.md).
- Dual statements in two columns that are blocks (theorems, corollaries, definitions) go
  one after the other with a comment; only plain paragraphs become a `sidebyside`.
- A proof printed after a two-column dual pair is a `proof` with `@ref` to the unprimed
  theorem.
- Exercise groups in the middle of a section are inline exercises; groups at the end are
  `exercises` divisions; "Miscellaneous exercises" at the end of a chapter is a
  chapter-level `exercises` division.

## Figures

All 22 cropped from the scan (labels "Fig. n" included), described from the picture.
Figs. 49/50, 61/62, 63/64 and 68/69 stand side by side in the original; here they are
separate figures one after another. Labels in Fig. 55 (P_4 at top right, P_2 at lower
left) were read on a 600-dpi zoom; the lower-left subscript is small and worn.
Redrawing is left for the later job.
