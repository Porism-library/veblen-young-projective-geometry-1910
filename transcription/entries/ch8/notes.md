# Notes: Chapter VIII, Projectivities in one-dimensional forms

Entry `ch8`, printed pp. 205-235, PDF 219-249. File: `source/entries/ch8.ptx`.
The chapter has all of its pages to itself. It begins with its heading at the top of p. 205
and ends with Exercise 2 of § 82 at the foot of p. 235. Chapter IX begins on p. 236
(PDF 250).

## What was done

- **Pass 1.** I read the OCR text of all 31 pages (`./scan pagetext`). The close-ups cut
  off the bottom third of most pages and a margin of some (the right on 219 and 221, the
  left on 220, 223 and 225). So I read every page from full-width zooms at 200-220 dpi
  (`zoom/pNNNa.png`, `zoom/pNNNb.png`). I made closer zooms where a mark was in doubt
  (`zoom/z228-*.png`, `z241-*.png`, `z243-ex.png`, `p225ex.png`). The manifest is in
  `manifest.md`.
- **Pass 2.** The whole chapter is in one file. §§ 73-82 are `section`s
  (`ch8-sec-73` ... `ch8-sec-82`). There are six `exercises` divisions, after §§ 75, 76,
  79, 80, 81 and 82, with 7, 9, 13, 12, 4 and 2 exercises. Prose comes from the OCR,
  checked against the images. All mathematics comes from the images.
- **Figures.** Figs. 85-97 were cropped with `./scan crop` (boxes in the manifest). I
  opened each crop. Figs. 85, 86, 87, 88, 90, 93, 94 and 97 were cropped again, a few
  points lower, to drop slivers of text above them.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.
- **Display count.** I counted the displays on every page against the file: p. 205: 1;
  206: 2; 207: 3; 208: 1; 209: 4; 210: 5; 211: 2; 212: 1; 222: 2; 224: 1; 233: 1;
  234: 1; 235: 4. The other pages have none. The formula in Ex. 13, p. 230, is printed
  inline after "show that", so it is an inline `<m>` (`\dfrac`).

## Structure and markup decisions (please check)

- **Footnote on the chapter heading (PDF 219).** It hangs on the first word ("If") of
  Theorem 1, as ch5, ch10 and ch11 do.
- **Two-column pairs (PDF 228-233).** Theorems 10/10′ and 12/12′, their corollaries
  (10/10′ Cor.; 12/12′ Cors. 1-3) and the two definitions of "perspective" (p. 215) are
  printed side by side. They are set one after the other, as ch5 does (Theorems 26/26′),
  with a comment. The proofs of Theorems 10/10′, 12/12′ and of the 10/10′ corollaries
  each cover both columns ("It will suffice to prove the theorem on the left"). So each is
  a paragraph after the pair that starts with an italic *Proof.*, not a `proof` of one
  block.
- **Unheaded italic statements set as theorems** (the standing rule). These are: the
  restatement of Theorem 1 (p. 205, `ch8-theorem-1-restated`); "Any two groups of this
  type are conjugate", three times (pp. 209, 209, 211, `ch8-theorem-type-N-conjugate`);
  "The set of all parabolic projectivities in a group of Type 1 above is a
  self-conjugate subgroup ..." (p. 211); "A number a will therefore have a square root
  ..." (pp. 232-233); and "The points of the conic C² may then be represented by the
  relations (1)" (p. 235), which holds the display (1). The last two stand in the middle
  of a paragraph, so the paragraph is split around them. The italic clause "the points of
  a conic form a field ..." (p. 232) is part of a sentence, so it is `<em>`.
- **Subgroup types 1-3 of § 75 (pp. 209-210).** Each is a paragraph ("1. *The set of
  ...*") with an id (`ch8-p-type-1/2/3`). The page later cites them ("Type 1 above",
  "Type 3", "Type 2, p. 209"), and those citations are xrefs to these paragraphs.
- **Propositions 1-8 of § 78 (pp. 221-222).** They are an `ol` with marker "1.". Item
  ids are `ch8-prop-1` ... `ch8-prop-8`. The italic statement of each is `<em>`, and the
  roman citation that follows it is plain text. The later references "Prop. 6, p. 222",
  "Prop. 1, p. 221" and "Prop. 4, p. 221" are xrefs to the items. Props. 7 and 8 hold
  displays.
- **Proofs with no heading.** Where the book argues without "Proof" ("This follows
  directly ...", "For from the relation ..."), the argument is a plain paragraph after the
  block.
- **Theorem 3 (p. 207).** Only the one-line "Proof. By Theorem 23, Chap. IV, Cor., ..."
  is in the `proof`. The indented "Analytically, ..." paragraph after it is outside the
  proof, since it leads to Cor. 1.
- **Hand-labelled displays.** There are two displays labelled (1): p. 207
  (`ch8-eq-73-1`) and p. 235 (`ch8-eq-82-1`). Both use `\tag{1}`, as ch6 does. The
  references to them ("relation (1)", "the projectivity (1)", "Equations (1)", "the conic
  (1)") are xrefs with the custom text "(1)".
- **Small type.** Four passages are printed in smaller type, and each is marked
  `<!-- Printed in small type. -->`:
  - p. 210, after Theorem 6;
  - p. 210, after Theorem 7;
  - p. 213, "Two conics in different planes ...";
  - p. 220, "This theorem is obvious ...".
- **Figure placement.** Each figure follows the block or paragraph it is printed in or
  beside. Where a figure interrupts a sentence on the page, a comment marks the place.
  Fig. 90 is printed beside the statement of Theorem 16 and is set after that theorem's
  proof. Fig. 97 is set after the paragraph it is printed beside (§ 82).

## Notation

- The projectivity sign is `\barwedge` (Theorem 1; Ex. 10, § 80). The perspectivity with
  centre is `\perspby{A''}` (p. 205). The cross ratio is `\crossratio`. The throw, the
  harmonic set, the quadrangular set and the groups are `\mathsf{T}`, `\mathsf{H}`,
  `\mathsf{Q}` and `\mathsf{G}`. All of these follow ch3-ch6.
- **Involutions.** The roman I (I, I₁, I₂, I₃) is `\mathrm{I}`. Π is `\Pi`. The
  identity, printed as a bold 1, is `\mathbf{1}` (pp. 221, 225, 230). The transformations
  A, B of § 80 are roman, so they are `\mathrm{A}` and `\mathrm{B}`, as in ch3. Γ and Σ
  are `\Gamma` and `\Sigma`.
- **p. 226 (PDF 240), Theorem 19, Cor.** In "the product I₂·I₁ is a projectivity" the
  I's are printed in italic. Everywhere else they are upright, so they are written
  `\mathrm{I}` here too, with a comment.
- **p. 233 (PDF 247), "whenever H₀ is satisfied".** H is printed in italic here. It is
  written `\mathrm{H}_0`, the form the book uses for Assumption H₀ (ch5, ch10, ch11), with
  a comment.
- **Exercise labels (a), (b), (c) (p. 211).** These are italic letters, so they are
  `<em>`.
- **"Type I", "Type IV", ... in Theorem 14, Cor. 1 (p. 220) and "Type *I*" in Ex. 11,
  § 80 (p. 231).** These are words of the text. In Ex. 11 the numeral is italic in roman
  text, so it is `<em>I</em>`, as ch5 marks "Type *III*".

## Marks read from the image (check these)

- **p. 214 (PDF 228), "if A′B′C′ are on the conic C²".** The page prints C², not C₁², at
  400 dpi (`zoom/z228-conic.png`). Kept as printed.
- **p. 214 (PDF 228), "the projectivity is on the conic C."** The C is printed without
  the superscript 2 (`zoom/z228-C.png`). Kept as printed, with a comment.
- **p. 227 (PDF 241), "Conversely, from the equation Π·I·Π⁻¹ follows Π·I = I·Π."** The
  equation has no right-hand side ("= I" is wanted), confirmed at 400 dpi
  (`zoom/z241-eq.png`). Kept as printed, with a comment. **Possible misprint.**
- **p. 229 (PDF 243), Ex. 8, "each of the involutions I₁. I₂."** The mark between I₁ and
  I₂ looks more like a period than a comma (`zoom/z243-ex.png`). It is read as a comma,
  with a comment. This is a faint mark that does not change the meaning.
- **p. 229 (PDF 243), Ex. 11, "unless Π is involutoric".** The Π is broken in the print
  (the OCR has "DJ"). Read as Π, with a comment.
- **p. 221 (PDF 235), Prop. 4.** It reads "the pairs of elements MN, AB′ A′B are three
  pairs", with no comma between AB′ and A′B, and the item ends with a comma. Both are kept
  as printed, with a comment.
- **p. 213 (PDF 227), first line.** "-corresponds" carries a speck before it, which the
  OCR read as a hyphen. It is not transcribed.
- **p. 205 (PDF 219), the footnote "(cf. Theorem 13, Cor. 3, Chap. VI)".** The OCR has
  "Cor. 8". The image shows 3.

## What looks wrong in the original (kept as printed)

- p. 227 (PDF 241): "from the equation Π·I·Π⁻¹ follows", with no right-hand side.
- p. 214 (PDF 228): "on the conic C²" and "on the conic C." The sense wants C₁² and C².
  These may be intended; I am noting them, not correcting them.

## References

- **References into transcribed entries (ch3-ch6) are xrefs** with the printed words as
  custom text, as the ch6 review settled:
  - ch3: theorem-8, corollary-9-3, example-2 ("Example 2, p. 70"), and
    theorem-group-of-correspondences ("cf. p. 67"; see the judgment below);
  - ch4: theorem-18, theorem-23, corollary-23 ("Theorem 23, Chap. IV, Cor."),
    theorem-26, corollary-26, theorem-27, corollary-27-1 and corollary-27-3, and
    definition-involution ("p. 102");
  - ch5: theorem-2, theorem-3, theorem-13, theorem-14, theorem-17, and sec-46
    ("§ 46, Chap. V");
  - ch6: corollary-12-3, corollary-13-2, corollary-13-3 and corollary-13-4, and the whole
    chapter ("Chap. VI").
- **Judgment: "cf. p. 67" (p. 220, PDF 234).** I pointed it to
  `ch3-theorem-group-of-correspondences` ("A set of correspondences forms a group ...",
  p. 67). The closer statement, that the correspondences leaving a figure invariant form a
  group, is `ch3-principle-invariant-figure` on p. 68. A reviewer may prefer that.
- **"Theorem 6′, Chap. V" (p. 216, PDF 230).** ch5 has no block for Theorem 6′; it states
  only Theorem 6. The reference is kept as printed words with `<!-- XREF: ... -->`
  naming ch5-theorem-6 as its dual.
- **References inside the chapter** are xrefs: theorems, corollaries, §§ 74 and 75,
  "Ex. 4", "Ex. 13, p. 230" (→ `ch8-exercise-79-13`), the props, the types, the displays
  (1) and the figures. "(Theorem 1, Cors. 2, 3, Chap. VIII)" in Prop. 8 links the two
  corollary numbers.
- No reference points into ch7 or ch9.

## Conventions to add

- **Involutions and transformations.** The roman I for an involution is `\mathrm{I}`
  (with subscripts `\mathrm{I}_1`). Π is `\Pi`. A bold 1 is `\mathbf{1}` (as in ch6).
- **Two-column theorem pairs** are set one after the other, as in ch5. A proof printed
  once for both columns is a paragraph after the pair, beginning with an italic
  *Proof.*.
- **Numbered lists of propositions** that the text cites ("Prop. 6, p. 222") are an `ol`
  with an id on each `li`. Each citation is an xref with the printed words.

## Renumbered divisions

PreTeXt numbers sections by chapter, so §§ 73-82 print as 8.1-8.10. Every reference to
them in this chapter is an xref.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 73 | 8.1 | ch8-sec-73 |
| § 74 | 8.2 | ch8-sec-74 |
| § 75 | 8.3 | ch8-sec-75 |
| § 76 | 8.4 | ch8-sec-76 |
| § 77 | 8.5 | ch8-sec-77 |
| § 78 | 8.6 | ch8-sec-78 |
| § 79 | 8.7 | ch8-sec-79 |
| § 80 | 8.8 | ch8-sec-80 |
| § 81 | 8.9 | ch8-sec-81 |
| § 82 | 8.10 | ch8-sec-82 |

Theorems and corollaries carry PreTeXt's chapter-prefixed numbers. The printed label of
each is in an `Original` comment.

## Not done

I did not build HTML or PDF; the worker and the reviewer do that. The figure crops are
scans and have not been redrawn. No macro was added to `main.ptx`.
