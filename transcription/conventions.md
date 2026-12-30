# Conventions: Veblen and Young, Projective Geometry, Vol. I (1910)

Rules decided while reviewing the pilot entry (the Introduction). Each rule gives a
reference page.

- **Book title above the first heading.** The book's title, PROJECTIVE GEOMETRY, printed
  above the Introduction's heading is not transcribed. Leave a comment saying it was left
  out. (p. 1, PDF 15)
- **Relative references in prose.** Phrases like "the next section", "the preceding
  section" or "the example of the preceding section" print no number. Keep them as plain
  words, not `xref`. Only printed numbers ("§ 2", "fig. 1", "(1)", "Chap. VI") become
  `xref`s. (p. 2, PDF 16; p. 7, PDF 21)
- **References into placeholder entries.** Keep the printed words, followed by
  `<!-- XREF: target-id -->`, until the target entry has been transcribed. Example:
  "cf. Chaps. VI, VII<!-- XREF: ch6, ch7 -->". (p. 9, PDF 23)
- **Text that continues after a display.** If the line after a display starts flush left,
  it continues the paragraph that holds the display (`md` inside `p`). Start a new `p`
  only when the next line is indented. (p. 6, PDF 20)
- **Two-column text pairs.** Pairs of short statements set in two columns are a
  `sidebyside` of two `p`. A `sidebyside` cannot stand inside a `p`, so the paragraph is
  split around it even when the printed sentence runs on through the pair. (p. 7, PDF 21)
- **Sans-serif capitals.** A sans-serif capital such as the class S is written
  `\mathsf{S}` (also S', S_1, S_2). (p. 2, PDF 16)
- **Roman-numeral assumptions.** Assumptions with Roman-numeral labels are a narrow `dl`
  with the numerals as titles, cited with `xref text="title"`. A range such as "I-VII" is
  two `xref`s joined by `<ndash/>`. (pp. 2-3, PDF 16-17)
- **Tables of symbols.** A numbered table of symbols, like Tables (1), (1') and (2), is an
  `md` holding an `array`. (p. 3, PDF 17)
- **Starred exercises.** PreTeXt numbers the exercises itself, so the star that the book puts
  before the number of a harder exercise stands at the start of its text: `* Show that ...`.
  The note that explains the star is at Exercise 3 of § 12. (p. 53, PDF 68)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
