# Notes: Notes and corrections (printed pp. 343-345, PDF 357-359)

## What was done
- Pass 1: manifest written (`manifest.md`). The entry is the last of the book; it runs from
  the heading on PDF 357 to the end of the six lines on PDF 359.
- Pass 2: `source/entries/notes-and-corrections.ptx`. Prose from the OCR checked against the
  close-ups and zooms; all mathematics read from the images. The close-ups of PDF 357 cut
  off the last word or two of each line, and the close-up of PDF 359 was empty (a few
  pixels); the right edge of 357 and 358 and the whole text of 359 were read from zooms.
- Pass 3: `./scan validate` clean, every reference has a target.
- No macros added; no figures.

## Structure
- Each note ("Page N. ...") is a `p` with id `notes-and-corrections-pN` (letter suffix
  where two notes name the same page). The second paragraph of the p. 186 note ("As pointed
  out ...", indented in the original) is its own `p`, `notes-and-corrections-p186b`.
- Displays: PDF 357: 0; PDF 358: 2 (a three-line `md` m_x, n_x, p_x aligned at "=", and the
  conic equation); PDF 359: 0. The file has 2. The text after each display starts flush
  left, so both displays are inside one `p` (conventions).

## References
- Every "Page N" heading of a note refers into another entry: printed words kept, followed by
  `<!-- XREF: page N (PDF N+14), ... -->` naming the chapter by the page map. Same for
  "Theorem 9" (p. 22), "Ex. 3, p. 25", "Ex. 15, p. 203", "the footnote on p. 183", "Theorem 7"
  (p. 186 and p. 301), "Theorem 11", "Theorem 20", "page 320", "page 321".
- "Chap. IX" -> `<xref ref="ch9" text="custom">Chap. IX</xref>` (PDF 357).
- Internal: "note to p. 53, Exs. 14, 15, 16" -> notes-and-corrections-p53a (PDF 357);
  "note to p. 304" -> notes-and-corrections-p304 (PDF 358);
  "note to p. 34" (PDF 358, p. 301 note) -> notes-and-corrections-p34b, the note on the
  definition of *section*, since the p. 301 note speaks of "section by a plane". There are two
  p. 34 notes; reviewer may prefer to point at the first or both.

## Judgments for the reviewer
- PDF 357, Page 44 note: digits read on zoom: "line 5 from bottom" (OCR 6), "p. 203" (OCR 208),
  "35 lines".
- PDF 357, Page 99 note: "p. 53" (OCR 58).
- PDF 357, Page 34 notes: the letter after "after" in the section note, and in "on π", is π
  (same shape as π_1, π_2 on PDF 358); OCR read x / z.
- PDF 357, Page 108 note: F printed sans serif -> `\mathsf{F}` (conventions).
- PDF 357, Page 88 note: "R^2" (superscript 2) against "R_1", "R_2" (subscripts), read on zoom.
- PDF 357, Page 137 note: "harmonic" (OCR "harmoric"); "vertex ;" spacing is typographic.
- PDF 358, Page 186 note: "a constant p" and "choosing p" read as italic Latin p (serifed
  descender, same glyph as in "p = 0"), not ρ. Mathematically ρ would be more usual, since p
  already names a line; listed for the reviewer, but the glyph shape says p.
- PDF 358, Page 186 note: a speck after "given an" (OCR "an,"): read as no punctuation, comment
  in the source.
- PDF 358, end of Beck paragraph: the mark after k_1/k_2 is faint; read as a period, comment
  in the source.
- PDF 358, Page 304 note: \overline{A} = \overline{\overline{A}} and the same for B (single bar
  left, double bar right), read on zoom.
- PDF 358, Page 308 note: A_1^2 (sub 1, sup 2), B^2, A^2, C^2, [M]; α (OCR @).
- Ellipses ". . ." in quotations set as `<ellipsis/>`.
- "Archiv der Mathematik" (roman in the print) is `pubtitle` per the standing rules.
- Hyphenated line ends joined: corre-sponding, construc-tion, pro-vided, con-tact. "coördinates"
  printed with diaeresis (PDF 358), kept.

## Looks wrong in the original (kept as printed)
- Nothing confirmed as a misprint. (The Page 22 note's "under the heading 2" is as printed.)

## Unreadable
- None.

## Renumbered divisions
- None.

## Conventions to add
- Page references to other entries' pages in this appendix are kept as printed words with an
  XREF comment; a page reference to a note in the same appendix ("note to p. 34") is an `xref`
  to that note's `p`, with the printed words as custom text.
