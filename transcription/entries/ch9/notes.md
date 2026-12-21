# Notes: Chapter IX (ch9), Geometric constructions. Invariants

Printed pp. 236–261, PDF 250–275, §§ 83–92.

## What was done

- **Pass 1.** I read the OCR text of PDF 250–275 and wrote `manifest.md`.
- **Pass 2.** I wrote `source/entries/ch9.ptx` from the heading on p. 236 to the end of p. 261 (Chapter X starts on a new page).
  - Prose comes from the OCR, checked against the page images.
  - All mathematics was read from the closeups or from zooms.
  - For PDF 251, 253, 255, 257, 259, 261, 263 and 265–275 the closeups cut off the right part of the text block. I read those pages whole from zooms in `zoom/`.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.
  - There are 76 displays (`md`), which matches a count made page by page from the scan (see "Display count").
  - There is a page comment for every printed page, 236–261.
- **Fig. 98.** Cropped with `./scan crop 260 48 200 306 159 98`, giving `assets/ch9-figure-98.pdf` and `.svg`. The printed label "Fig. 98" is inside the crop. The caption is empty, following ch10's practice.
- **Macros.** None added. The entry uses the existing `\crossratio` and `\persp`, plus `\barwedge`.

## Markup choices for the reviewer

- **Propositions.** Propositions K₂ (PDF 256) and Kₙ (PDF 269) are `proposition` blocks titled `K_2` and `K_n`. PreTeXt prints "Proposition 9.n (K₂)", and these blocks share the theorem counter.
- **Statements without a heading.** Under the standing rule, these italic statements set as results with no heading are marked up as blocks:
  - the theorem that φ and ψ are powers of αδ − βγ (PDF 272), `ch9-theorem-invariant-powers`;
  - the opening statement of § 92 (PDF 274), `ch9-theorem-field-root`;
  - the two corollaries on PDF 275.

  Other italic sentences inside running prose are left as `em`: PDF 255 (twice), 257, 260, 261, 272 and 273.
- **Problems.** Problems 1–3 (PDF 260–263) are `problem` blocks holding their paragraphs directly. The italic problem statements are `em`.
  - Problem 3 runs to the EXERCISES heading on PDF 263. That includes the nine-point display (5) and the configuration symbols.
- **Proofs.** Only the arguments printed with *Proof.* are `proof` (Theorems 1 and 3). Other arguments are plain paragraphs.
- **Small type.** The small-type passages on PDF 250–251 and PDF 259–260 are marked `<!-- Printed in small type. -->`.
- **The 1–3 list in § 92** (PDF 274) is an `ol` with marker "1.".
- **Footnote positions.**
  - Footnote * on PDF 254 is printed after the display "y = px + q.*". PreTeXt allows no `fn` inside `md`, so it hangs on the words that introduce the display. A comment records this.
  - Footnote * on PDF 269 has its mark printed before the word "We". It is attached after "polynomial.", and a comment records this.
- **Configuration symbols** (PDF 263, 264) are `array{|cc|}` with `\hline`, as ch2 writes them. In Ex. 4 the symbol is inline, as printed.
- **Sans-serif letters.** K (domain of rationality) and S, S′, F, F′, Fⱼ are `\mathsf`, read from the glyph shapes. Assumptions and propositions are roman: A, E, P as text, and `\mathrm{H}_0`, `\mathrm{K}_2`, `\mathrm{K}_n`. This matches ch10 and ch11, which already cite `ch9-sec-85` and `ch9-sec-88` for these propositions.

## Possible misprints, kept as printed

- **PDF 257, proof of Theorem 3:** "extended space *S′*" is printed with an italic S′, not the sans-serif S′ used everywhere else. Kept as `S'` with a comment.
- **PDF 267:** "(under *K*₂)" is printed with an italic K, not the roman K of Proposition K₂. Kept as `K_2` with a comment.
- **PDF 266 and 268:** the transformed quadratic form is printed `a′ₓ`, with no exponent 2 and a subscript x, not x′. The places are "of the new form a′ₓ" (twice) and "the forms a′ₓ, b′ₓ". Zoomed (`zoom/p266ax.png`) and kept as printed.
- **PDF 275:** "mutiplication" is printed so (zoomed). Kept, with a comment.
- **PDF 269:** "satisfies" in Proposition Kₙ looks like "satisfics" because the e is broken. Read as "satisfies", with a comment (a faint mark that does not change the sense).

## Judgments to check

- **w or ω, PDF 262–263.** The roots of k² + k + 1 = 0 are printed as an italic letter with pointed bottoms, which I read as Latin *w*, not ω. No ω on these pages gives a comparison.
- **Ex. 13 or Ex. 18, PDF 268, Ex. 2 of § 87.** The page reads "Ex. 13, p. 230"; the OCR gave "Ex. 18". Zoomed (`zoom/p268ex.png`), and it is 13.
- **m ≤ n − 1, PDF 275.** The sign is printed as ≦ (two bars under <). It is written `\leq`, the plain form.
- **Steinitz footnote, PDF 275.** "Körper" has its umlaut worn in the print; written Körper. The article title is `articletitle`; the journal is `pubtitle`.
- **"co-ordinates", PDF 265.** It is hyphenated across a line end, so it is written "coördinates", the entry's own spelling.

## References to other entries

Links to transcribed entries are `xref`s:
- § 48, § 52, § 54 → ch6-sec-48, ch6-sec-52, ch6-sec-54
- Theorem 11 Cor. 4 and Theorem 13 Cor. 2, Chap. VI → ch6-corollary-11-4, ch6-corollary-13-2
- Theorem 27 Cor. 1, Chap. IV → ch4-corollary-27-1
- § 36, Chap. IV → ch4-sec-36
- § 66, § 72 and Theorem 7, Chap. VII → ch7-sec-66, ch7-sec-72, ch7-theorem-7
- Ex. 8, p. 105 → ch4-exercise-39-8
- Ex. 2, p. 100 → ch4-exercise-36-2
- Ex. 3, p. 51 → ch2-exercise-19-3
- page 46 → ch2-sec-18 (the footnote there has no id, as in ch4 and ch7)
- Ex., p. 187 → ch7-exercise-66-a
- Introduction (p. 11) → introduction and introduction-sec-4

Chapter VIII is still a placeholder, so these are printed text with `<!-- XREF -->` comments:
- Theorem 20, Chap. VIII
- Theorem 23, Chap. VIII
- Theorem 4, Cor., Chap. VIII
- Ex. 13, p. 230 (PDF 244)

## Renumbered divisions

None beyond the book-wide practice: §§ 83–92 are `section`s numbered by PreTeXt (9.1–9.10), with the printed § number in each `Original` comment and in the ids `ch9-sec-83` … `ch9-sec-92`. Other entries already cite `ch9-sec-83`, `-85`, `-88` and `-89`, and those ids now exist.

## Conventions to add

- Proposition K₂ and Kₙ: a `proposition` titled with the roman label (`\mathrm{K}_2`).
- Domain of rationality K, and the fields F, F′, Fⱼ: `\mathsf`, like the spaces S, S′.

## Display count (PDF page: displays)

252: 3, 253: 2, 254: 7, 258: 6, 259: 3, 261: 6, 262: 7, 263: 3, 265: 7, 266: 4, 267: 6, 268: 3, 269: 3, 270: 4, 271: 4, 272: 3, 273: 1, 274: 3, 275: 1. Total 76, the same as the file.
