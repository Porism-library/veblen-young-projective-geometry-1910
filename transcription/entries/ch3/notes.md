# Notes: Chapter III (ch3), printed pp. 55–78, PDF 69–92

## What was done

- Pass 1: read the OCR of PDF 69–92 and every page. Wrote `manifest.md`.
  The close-ups of the odd (recto) pages are cut off on the right, so every odd page was read from two full-width zooms (`zoom/p0NNa.png`, `p0NNb.png`) instead.
  The close-ups of the even pages are complete, except that PDF 82 loses its first letter or two on the left (read from the OCR).
- Pass 2: transcribed the whole chapter into `source/entries/ch3.ptx`, from the heading CHAPTER III (top of PDF 69) to Exercise 13 of § 29 (foot of PDF 92).
  Prose comes from the OCR, checked against the images. Mathematics comes from the images.
  Doubtful subscripts were zoomed at 300 dpi (PDF 76, 77, 78, 83, 84) and two glyphs at 600 dpi (PDF 77, 85).
- Figs. 22–32 were cropped with `./scan crop` into `assets/ch3-figure-22` … `-32`. Each crop was checked by rendering the same box with `./scan zoom`. The crops of Figs. 25 and 26 were redone to leave out text from the line above.
- Added two macros to `source/main.ptx`: `\persp` and `\perspby`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays were counted page by page against the scan (22 in all: PDF 71: 2, 72: 3, 74: 2, 77: 3, 78: 2, 79: 4, 89: 4, 91: 2), and all are present.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 21 | Section 3.1 | ch3-sec-21 |
| § 22 | Section 3.2 | ch3-sec-22 |
| § 23 | Section 3.3 | ch3-sec-23 |
| § 24 | Section 3.4 | ch3-sec-24 |
| § 25 | Section 3.5 | ch3-sec-25 |
| § 26 | Section 3.6 | ch3-sec-26 |
| § 27 | Section 3.7 | ch3-sec-27 |
| § 28 | Section 3.8 | ch3-sec-28 |
| § 29 | Section 3.9 | ch3-sec-29 |

In this entry, "§ 26" and "§ 28" are `xref`s with `text="custom"` and the printed words.
Theorems, lemmas, corollaries, examples and figures follow ch10's practice: plain `xref`s, so PreTeXt prints its own number ("Theorem 3.x", "Figure 3.x"). The printed number is in each `Original` comment.
The items I–X of § 24 are a narrow `dl`; "cf. IV" is `xref text="title"`.

## References into other entries (left as printed with `<!-- XREF -->`)

- Chap. II, § 13 (PDF 70): `ch2-sec-13`.
- Chap. II, § 13, p. 35 (PDF 79): `ch2-sec-13`, page 35 (PDF 49).
- Theorems 11–13, Chap. I (PDF 73, 74).
- Theorem 1, Chap. II (Desargues's theorem) (PDF 75).
- Theorem 3, Chap. II (PDF 76, 83).
- Ex. 3, p. 47 (PDF 92): Exercise 3 of Chap. II, page 47 (PDF 61).

The id `ch2-sec-13` follows the pattern of the other entries (`chN-sec-M`) and is a guess until Chapter II is transcribed.

Page references inside this entry are `xref`s with the printed words:
- "(p. 58)" (PDF 79) goes to the paragraph `ch3-p-greek-letters`, where p. 58 says projectivities are denoted by Greek letters.
- "(cf. fig. 32, p. 77)" (PDF 87): "fig. 32" is a plain `xref` to Fig. 32, and "p. 77" is an `xref` with `text="custom"` to the same figure.

## Conventions to add

1. **Perspectivity sign** (= over a small ∧) is `\persp`. With the center or axis printed above it, it is `\perspby{X}` (for example `\perspby{S_1'}`). Both are in `main.ptx`. The **projectivity sign** (a bar over ∧) is `\barwedge`, as in ch10.
2. **Assumption labels** "(A, E)" after a theorem are left at the end of the statement's last paragraph. PreTeXt sets them in italic, but the page prints them upright. The same goes for the upright parenthesis "(The lines may be in the same or in different planes.)" in Theorem 1 (PDF 73).
3. **Definitions in two columns** (PDF 69) are a `definition` whose `statement` holds a `sidebyside` of two `p`. The first pair is printed with DEFINITION at the head of each column; that heading is given once by the block, and a comment says so.
4. **Labelled items and postulates** (I–X of § 24; G 1–G 5 of § 25) are a narrow `dl` with the labels as titles, like the Introduction's assumptions. G 1–G 4 and G 5 sit inside their definitions. Their italic text is `<em>`, since PreTeXt sets definitions upright.
5. **Unheaded italic statements** are blocks: three `theorem`s on PDF 81 ("as theorems, the following"), one `theorem` on PDF 81 ("lead now immediately to the theorem"), and one `principle` on PDF 82 (the text calls it a "general principle").
6. **Correspondences** named by Greek capitals that look Latin are upright: `\mathrm{A}`, `\mathrm{B}`, `\mathrm{M}`, `\mathrm{H}`, with `\Gamma`, `\Delta`. The identity is bold `\mathbf{1}`.
7. **Sans-serif capitals**: throw `\mathsf{T}`, quadrangular set `\mathsf{Q}`, system `\mathsf{S}`, group `\mathsf{G}`, figure `\mathsf{F}`. This extends the convention for S.
8. **Examples** with an italic title ("EXAMPLE 1. *A group of projectivities …*") are an `example` with that `title`.
9. **A proof whose word "Proof." is missing** (Corollary 2 of Theorem 1, Lemmas 1 and 2: "For, when …", "For let …") is plain paragraphs after the block, as the skill says.

## Judgments a reviewer should check

- PDF 69: in the first pair of definitions, each column has its own DEFINITION heading. Here they form one `definition` block with a `sidebyside`.
- PDF 72: the heading DEFINITION carries footnote * (Poncelet). PreTeXt allows no footnote on a heading, so it hangs on the first word "Two" of the statement, with a comment.
- PDF 74: the paragraph "It is to be noted that a geometrical order …" is printed in small type, with Fig. 23 set to its left. It is a plain `p` preceded by a comment, as ch10 does. Its italic clause is `<em>`.
- PDF 74, display: "ABCD ⩞ AB′C′D′ ⩞ BB′C″S ⩞ BADC" with S, D and C′ over the signs. It was read as BB′C″S, and Fig. 23 agrees (S, C″, B′, B are on the line SB).
- PDF 75: Fig. 24 is printed between the statement of Theorem 3 and its proof. Here the figure follows the theorem, so that the proof can stay inside the theorem.
- PDF 76: the Corollary's display was zoomed. The last sign is the perspectivity sign (double bar), and the label is S_{n − 1, n}. The proof's "(fig. 25.)" keeps the period inside the parenthesis, as printed. So does "(fig. 28.)" on PDF 84.
- PDF 77, proof of Theorem 4: the second and third labels are both S_2 ("[P₁] ⩞S₁ [P] ⩞S₂ [P′] ⩞S₂ [P₂]"), confirmed by zoom.
- PDF 77, footnote: "Hence," is printed as a period with a faint tail. It is read as a comma (comment in the source).
- PDF 78: "replace any l_k(= l_i) by a line l_k″(≠ l_i)": a double prime (zoomed). The old ≠ is `\neq`.
- PDF 78: "[P] ⩞S₁′ [P₁′] ⩞S₃′ [P₃] ⩞S₄ …", printed centred in the column beside Fig. 26, is treated as a display. The longer chain before it is inline, as printed.
- PDF 79: II's two equations are printed on lines of their own, with "follows" at the left margin between them. They are two displays with the word "follows" between them.
- PDF 81: G 3 "holds for every element a of G": "of G" looks upright, as at the end of the other postulates. It is kept outside the `em`.
- PDF 83, Example 1: "quadrangle SS₂B₂A₂", "S₁S₃B₁A₁", "line S₃B₁", "lines A″A₁, m", "line AA₂": all zoomed.
- PDF 84, Example 2: "SS₂A₁A₂", "Q(MAA′, MA″A₁′)", "SS₁A₁A₂′": zoomed.
- PDF 83 and 84: Figs. 27 and 28 sit in a text wrap. A rectangular crop cannot leave out the lines of text beside them, so those lines are in the crops (the descriptions say so). Fig. 27 also shows three short pencil strokes by a reader.
- PDF 85, Ex. 5: **α or a?** The first face and "(la, …)" print a glyph that, at 600 dpi, has the shape of an italic Latin a. It does not have the shape of the α on PDF 278 (zoom `z278-alpha.png`). β, γ, δ around it are Greek, so α is meant. It is transcribed as printed (a), with a comment. **A person should decide.**
- PDF 86–87: Fig. 29 is printed on PDF 86, beside the statement of Theorem 9. Here it follows the theorem and its proof.
- PDF 88: Fig. 30 sits inside the first paragraph of the proof of Theorem 10. It follows the theorem.
- PDF 88: the point that the first paragraph of the proof of Theorem 10 calls D₃ has the same name as the D₃ of the third paragraph. Both are printed D₃ (zoomed); kept.
- PDF 90: Fig. 31 is inside the proof of Theorem 11. It follows the theorem, together with Fig. 32 (PDF 91).
- PDF 91: the two displays and the sentences after them begin flush left, so they continue the proof's last paragraph.
- PDF 91, Theorem 12: "(A,E)" is printed without a space in a tight line. It is set as "(A, E)", with a comment.
- PDF 91: "a homology with plane A′B′D′ and center C′ transforms E′ into a point on the line E′C′" is as printed.
- The reader's pencil marks (circles, underlining, the handwritten l, l′, l″ beside Figs. 22 and 23, and the X beside Theorem 2) are not transcribed. They do appear in the figure crops, and the descriptions of Figs. 22 and 23 say so.

## What looks wrong in the original (kept as printed)

- PDF 75, Theorem 3: "S, S′ S″": no comma after S′ (zoomed).
- PDF 85, Ex. 5: italic a for the face α (see above).

## Not done here

No HTML or PDF build (left to the worker and reviewer). The figure descriptions were written from the crops. The SVGs were not viewed.
