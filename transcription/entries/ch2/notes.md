# Notes: Chapter II (ch2), printed pp. 34–54, PDF 48–68

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`, and the
  finished entries `introduction.ptx` and `ch10.ptx` (with their notes and review) for the
  book's house practice.
- Pass 1: OCR text of PDF 48–68 with `./scan pagetext`; every page read on the close-ups.
  The close-ups of PDF 51, 53, 55, 61, 63, 65, 67, 68 cut off the right part of the text
  block, so those pages were read on `./scan zoom` bands instead (files in `zoom/`).
  Manifest in `manifest.md`.
- Pass 2: the whole chapter in `source/entries/ch2.ptx`, from the heading CHAPTER II to
  Exercise *26 of § 20. Page comments for every printed page 34–54. Figures 14–21 cropped
  with `./scan crop` (`assets/ch2-figure-14` … `-21`); each crop was checked on a zoom of the
  same box and re-cut where it caught part of a text line or clipped a label.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macro added to `main.ptx`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 13 | Section 2.1 | ch2-sec-13 |
| § 14 | Section 2.2 | ch2-sec-14 |
| § 15 | Section 2.3 | ch2-sec-15 |
| § 16 | Section 2.4 | ch2-sec-16 |
| § 17 | Section 2.5 | ch2-sec-17 |
| § 18 | Section 2.6 | ch2-sec-18 |
| § 19 | Section 2.7 | ch2-sec-19 |
| § 20 | Section 2.8 | ch2-sec-20 |

The chapter itself refers to none of its sections by number. Theorems 1, 1′, 2, 2′, 3, 3′
and the corollaries are renumbered by PreTeXt on the block counter; references to them are
plain `xref`s and the printed numbers are in the `Original` comments.

## References into other entries (printed words kept, `<!-- XREF -->` added)

- PDF 49: "(cf. footnote, p. 5)" → the footnote on *correspondence* in the Introduction,
  § 2, p. 5 (PDF 19). That footnote has no `xml:id`, and the entry is not mine to edit.
- PDF 50: "the next chapter (p. 56)" → ch3, p. 56 (PDF 70).
- PDF 58: "the triple system (1), p. 3" → `introduction-table-1`.
- PDF 62: "Chap. IV, § 31" → `ch4-sec-31`.
- PDF 63: footnote, "§ 30, Chap. IV" → `ch4-sec-30`.
- PDF 64: "(Chap. IV)" → `ch4`.

Page references inside the chapter are `xref`s with the printed words: "page 41" (PDF 59, and
§ 18 Ex. 2, PDF 61) → `ch2-p-notation`; "cf. p. 51" (§ 20 Ex. 2, PDF 66) → `ch2-p-pentagons`.

## Conventions to add (choices the conventions file does not make)

1. **Dual definitions and theorems set in two columns** (PDF 48–49, 49–50, 58): two
   consecutive `definition` blocks, with a comment saying they stand side by side. The
   convention for two-column pairs (a `sidebyside` of two `p`) cannot hold a `definition`
   block, and the standing rule keeps the block. A page break falling inside both columns
   gets a page comment in each block ("left column", "right column").
2. **An EXERCISE heading in the middle of a section** (§ 13, PDF 50; § 14, PDF 51), with the
   section's text going on after it: an inline `exercise` titled "Exercise". An `exercises`
   division must end its section: PreTeXt rejects a `conclusion` after it (tested), and a
   `definition` could not stand in one anyway. PreTeXt will label these two as
   "Checkpoint". At the end of a section, EXERCISE(S) is an `exercises` division, as in ch10.
3. **Starred (harder) exercises** (§ 20, Exs. *19, *20, *21, *24, *25, *26, PDF 68): the
   asterisk is recorded only in the `Original` comment. A `title` of "*" would print
   "Exercise 2.8.19 *." — **a reviewer should decide** whether the star must be visible.
4. **Configuration symbols** (boxed matrices, PDF 52–54, 67–68): `array` with `|` columns and
   `\hline`. Those set in the line of text (§ 20, Exs. 10, 13, 17, 18) are `m`; those on a
   line of their own are `md`. The first, labelled matrix on PDF 52 has its rules run across
   the row labels too, since `\cline` was avoided (not sure it works in MathJax).
   The five-point symbol on PDF 53 marks off its first row and column with **dashed** rules;
   they are set as solid rules (dashed rules need a LaTeX package PreTeXt may not load).
5. **The old factorial sign** (a bar to the left of the number and a rule under it, § 20
   Exs. 15, 16, PDF 67): set as the modern `9!`, `(n - 2)!` (scans.md: an old sign with a
   modern equivalent of the same meaning), with a comment.
6. **Combinations** ₙC_r: `{}_nC_r`.
7. **Assumption H₀** (PDF 59): an `assumption` block titled `\mathrm{H}_0`; "(A, E)" after
   theorem statements is plain text (printed upright, as the Introduction does).
8. **Notes 1 and 2** (PDF 62, small type with a "Note" heading): `note` blocks. Small type
   without a heading (PDF 65) is a plain `p` with `<!-- Printed in small type. -->` (ch10's
   practice). The italic introduction to § 20's exercises is an `introduction` whose
   paragraph is in `em`.
9. **A proof separated from its theorem** by a sentence (Theorem 3, PDF 61): a `proof`
   with `@ref` after that sentence (pitfalls.md). PreTeXt may print "Proof (Theorem …)".

## Judgments a reviewer should check

- PDF 55: "the trace of the line P_iP_j by P_ij": the subscript of the last P is worn; ij
  is the only reading the sentence allows. Comment in the source.
- PDF 61, § 18 Ex. 2: the subscripts of the 5-plane read at 600 dpi: π₃₄₅₆, π₂₄₅₆, π₂₃₅₆,
  π₂₃₄₆, π₂₃₄₅ (the first only at 300 dpi, where it reads 3456; it also fits the pattern).
- PDF 61, § 18 Ex. 3: "an edge p_ij" is a lower-case p on the page, kept.
- PDF 61, § 18 Ex. 4: an ink blot covers part of "regard" and "tetrahedron"; the remaining
  letters fit these words. Comment in the source.
- PDF 63, footnote †: "may be made" — the "b" of "be" is broken on the page ("l e"); and
  "lines, etc." — the comma is faint and might be a semicolon. Kept at the sensible reading.
- PDF 68, § 20 Ex. 22: "l₁. l₂." — the mark between them looks like a period; read as the
  comma of a list, with a comment.
- PDF 58: the footnote mark * is printed after both "quadrangle." and "quadrilateral." in
  the two columns, for one footnote; the note hangs on the first, the second mark is in a
  comment.
- PDF 55: the footnote * on the title THE THEOREM OF DESARGUES hangs on the first word of
  the statement (no footnote in a title), with a comment.
- Old-style 3 looks like 8 throughout (a₁₃, P₁₃, D₁₃, l₃₄₅ …); read as 3 everywhere, as the
  sense requires. The OCR reads them as 8.
- Theorem 3′ (PDF 63): in "a₁ to a₁′" the word "to" is printed upright inside the italic
  statement; treated as typography.
- ω (PDF 49–50) and π (PDF 48–49, 61, 65) are clearly Greek on the page.

## What looks wrong in the original (kept as printed)

- PDF 51: "Two vertices are adjacent if in the dual relation."
- PDF 61, § 18 Ex. 3: "P₁, P₂, P₃, P₄, P₅, are vertices" (comma before "are").
- PDF 66, § 20 Ex. 6: "the pair of opposite points a₁a₄, a₂a₃" (vertices of the
  quadrilateral called "points").
- PDF 68, Ex. *20: "two dual figures, respectively an (n + 2)-point circumscribing the
  figure of (n + 2) (n − 1)-spaces" — only one figure is named.
- PDF 68, Ex. *26: "(r = 1, 2 ⋯, n − 1)", no comma after 2.

## Marks that are not the book's

Reader's pencil underlining and circling on PDF 48–49, 50, 54–55, 58–59, 61, 63, a pencil
note "see P. 343" beside Ex. 16 (PDF 67), red pencil tracing in Figs. 14 and 19 (mentioned
in their descriptions, since the crops keep it), and an ink blot on PDF 61. None
transcribed.

## Figures

Figs. 14–21 are crops with the printed label inside, an empty `caption` (the book's
practice), and a `description`. Fig. 17 stands beside Assumption H₀ and the paragraph after
it on the page; it follows the assumption here. Fig. 16 is printed between Theorem 2 and its
proof and Fig. 19 inside the proof of Theorem 3; both follow the proof here.

## Display count

PDF 52: 2, PDF 53: 5, PDF 54: 1, PDF 57: 1, PDF 63: 1, PDF 68: 2 — the file has the same.
