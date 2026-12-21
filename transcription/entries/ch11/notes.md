# Notes: ch11, Chapter XI, Families of lines (printed pp. 298–334, PDF 312–348)

## What was done

- Pass 1: read the OCR of PDF 312–348 and every page on the page images; manifest in
  `manifest.md`.
- Pass 2: wrote `source/entries/ch11.ptx`. The close-ups for many pages cut off one
  margin, so every page from PDF 316 on was read from two full-width zooms
  (`zoom/pNNNa.png`, `pNNNb.png`), with 600-dpi zooms where a glyph was in doubt.
  Prose from the OCR checked against the images; all mathematics from the images.
- Figures 108–115 cropped with `./scan crop` (`assets/ch11-figure-108` … `-115`), each with
  an empty caption (the original prints only "FIG. n") and a description.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`.

## Structure decisions (reviewer, please check)

- Sections §§ 103–111 are `section`s titled as printed (ids `ch11-sec-103` … `-111`); each
  "EXERCISES" block is an `exercises` division at the end of its section. § 109 prints the
  singular "EXERCISE" with one unnumbered exercise: title "Exercise", one `exercise`.
- Chapter-heading footnote (*): moved to the first words of § 103 ("The following
  theorem,") with a comment. Its "page 261" is printed words + XREF comment (ch9 is a
  placeholder). (PDF 312)
- Theorems 4/4' and 5/5' are printed side by side in two columns (PDF 313). They are four
  consecutive `theorem`s; the proof printed below them ("the theorem on the left") is the
  `proof` of 5'. 
- "THEOREM 13. DEFINITION." and "THEOREM 20. DEFINITION." are `theorem`s titled
  "Definition"; Theorem 22 titled "Definition of null system"; Theorem 21 titled
  "Sylvester's theorem" with its footnote (Comptes Rendus) moved to the start of the
  statement, since a title can hold no footnote. (PDF 326, 334, 337, 338)
- Theorems 19 (§ 108) and 29 (§ 110), and the definition of § 106, are run in after the
  section heading on the page; here they begin their sections.
- Theorem 20's proof is taken to run to the end of the paragraph on special complexes at
  the top of PDF 335 ("…for a special complex.").
- Small type (three passages: PDF 314 "The last remark implies…", PDF 322 "The proof of
  Theorem 11 given above…", PDF 345 "Corollary 1 shows…"): plain `p` with the comment
  `<!-- Printed in small type. -->`. See "Conventions to add".
- Two-paragraph footnote on PDF 331 (§ 107, on "§ 105"): joined into one `fn` (fn holds no
  `p`), with a comment.
- Footnote mark printed after a display (PDF 347, Klein's coördinates): the `fn` follows
  the `md`, with a comment.
- "or" / "or," between displays: PDF 344 "or" is a word between two displays; PDF 342
  "or," stands in the margin of the fraction, kept inside the second line of that display
  as `\text{or,}`.
- Theorem 24 proof: (a) and (b) are separate paragraphs, letters in `em` (italic on the
  page).
- Theorem 14's labels (1)–(4) are upright on the page inside the italic statement; they are
  plain text in the statement.

## Numbering and references

- PreTeXt numbers the chapter's blocks 11.1, 11.2, … on one counter with the definitions
  and corollaries, so printed "Theorem n" does not equal the build's number. Every block
  has `<!-- Original: … -->`. In-chapter references are plain `xref`s ("Theorem 6" →
  `<xref ref="ch11-theorem-6"/>`), likewise figures, exercises, § numbers and corollaries.
  Plural forms ("Theorems 14, 15", "Corollaries 1 and 2", "Theorems 11 and 12") keep the
  printed word and use `text="global"` xrefs.
- Displayed equations: printed (1), (2), (3) restart in §§ 109, 110, 111, so they are
  hand-labelled with `\tag{n}` and cited with `text="custom"` xrefs ("Equation (1)").
- References into other entries (all placeholders): printed words + `<!-- XREF: … -->`:
  Theorem 6 and 12, Chap. III (ch3); Theorems 17, 18, Chap. IV and "Ex. 6, p. 105" (ch4);
  Theorem 13, Chap. V, "Ex. 19, p. 138", "Ex. 1, p. 137" (ch5); Chap. VII (ch7);
  § 76, Theorem 12 Cor. 1, Theorem 20, Chap. VIII (ch8); "page 261" (ch9);
  Chap. I, § 12 (ch1).

## Renumbered divisions

None renumbered by label: §§ 103–111 become sections 11.1–11.9 (printed § numbers in the
`Original` comments; ids `ch11-sec-103` … `ch11-sec-111`). A reference from another entry
to "§ 105" etc. should be an xref to `ch11-sec-105` and so on.

## Conventions to add (choices this entry had to make)

1. Small type (remarks, historical notes): plain `p` preceded by
   `<!-- Printed in small type. -->`.
2. Projectivity sign ⊼ (bar over wedge, as in "abq ⊼ a'b'q"): `\barwedge`.
3. Displayed equation labels that restart in each section: `\tag{n}` and
   `xref text="custom"`.
4. Block references inside the chapter: plain `xref` (PreTeXt's number), `text="global"`
   after a printed plural.
5. Roman involution letter I: `\mathrm{I}`; Propositions K2, Kn: `\mathrm{K}_2`,
   `\mathrm{K}_n`; assumption H0 in the chapter footnote: `\mathrm{H}_0`.
6. Roman superscripts IV, V on p, a (PDF 344–345): `^{\mathrm{IV}}`, `^{\mathrm{V}}`.
7. Barred points (proof of Theorem 11): `\bar{A}`, `\bar{\bar{A}}`.
8. Exercises: `exercises` division titled "Exercises" (or "Exercise") at the end of its
   section; an italic note before the exercises goes in its `introduction` as `em`.

## Looks wrong in the original (kept as printed)

- PDF 333 (p. 319), proof of Theorem 19: "the congruence b′e′d′e′". The second letter is
  an e on the 600-dpi zoom (`zoom/p333-bcde2.png`); c′ is expected (the lines were named
  "b′, c′, d′, e′" a line earlier). Kept as printed, with a comment. **Reviewer: confirm.**
- PDF 337 (p. 323): "the complex contains no lines not in S" has no period before "To do
  so" (checked at 600 dpi, `zoom/p337-S.png`). Kept.
- PDF 342 (p. 328), Theorem 27: p42 is given as −|x2 x4; y2 y4| while on p. 327 it was
  |x4 x2; y4 y2| (the same value). Kept as printed; not an error.
- PDF 345 (p. 331), Corollary 2: "… + a34 p34 − a24 p42 + a23 p23 = 0" (a24 with a minus,
  not a42). Kept as printed (checked on a zoom).

## Faint or broken marks (kept at the sensible reading, with comments)

- PDF 316: "with respect to P, P.′" — the prime of the last P′ is printed after the
  period; read P, P′.
- PDF 326 footnote: "cor gruence" with a broken n; read "congruence".
- PDF 339: a speck like a comma between "THEOREM" and "25"; ignored.
- PDF 342: "(y1; y2, y3, y4)" — the first separator looks like a semicolon; read as a comma.
- PDF 342: q14 determinant, the subscript of the lower-left v is a blot (`zoom/p342-q14.png`);
  v1 supplied, as the pattern of the other determinants requires, with an UNREADABLE
  comment.
- PDF 343: the "l" in "a line l," of the § 109 exercise is broken (looks like "!"); read l.
- PDF 343: a stray mark before the 0 in Theorem 31's equation (1); ignored.
- The font's subscript 3 looks like 8 throughout (p18 for p13, a28 for a23); read as 3.

## Other points for the reviewer

- PDF 318 footnote (Sannia): the pages read "262–263" on the zoom (OCR "262-268").
- PDF 344 footnote prints "Bocher" with no circumflex; kept.
- PDF 319: in the proof of Theorem 11, "the line ĀB̄ … is projective with AB" kept as
  printed.
- PDF 323 (Corollary 2 proof): "P, P′, Q′, Q, and M" — that order is printed.
- PDF 337: "Since l is any line on P34 and not on π" (after "any line through P34 and
  not on ρ" on PDF 336) — kept as printed.
- Greek/Latin: α (plane) and a (line) both occur in the proof of Theorem 8 (PDF 316) and
  are clearly different on the zoom; ρ (plane) and p (line) in § 108 likewise.
- Figure descriptions were written from the crops; labels in Fig. 114 (P12 … P51, p1 … p5)
  are small and should be checked against the page (PDF 335).

## Display count per page (file = page)

PDF 318: 2; 336: 1; 338: 1; 341: 6; 342: 7; 343: 5; 344: 7; 345: 6; 346: 2; 347: 1;
348: 1. No other page has a display.

## Effort

One session: survey and reading of 37 pages, writing in four parts with validation after
each.
