# Notes: Chapter I (ch1), printed pp. 15–33, PDF 29–47

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md),
  `transcription/conventions.md`, the finished Introduction and Chapter II (and ch2's notes)
  for the book's house practice.
- Pass 1: OCR text of PDF 29–47 with `./scan pagetext`; every page read on the close-ups.
  The close-ups of PDF 31, 33, 35, 37, 41, 43, 45, 47 cut off the right part of the text
  block; those pages were read on `./scan zoom` bands (files in `zoom/`). PDF 45–47 (§ 12,
  dense subscripts) were read entirely on 300-dpi bands. Manifest in `manifest.md`.
- Pass 2: the whole chapter in `source/entries/ch1.ptx`, from the heading CHAPTER I to the
  footnote of Exercise *3 of § 12 (end of p. 33). Page comments for every printed page
  15–33. Figures 3–13 cropped with `./scan crop` (`assets/ch1-figure-3` … `-13`); each crop
  was checked on a zoom of the same box and re-cut where it caught part of a text line.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macro added to `main.ptx`.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 6 | Section 1.1 | ch1-sec-6 |
| § 7 | Section 1.2 | ch1-sec-7 |
| § 8 | Section 1.3 | ch1-sec-8 |
| § 9 | Section 1.4 | ch1-sec-9 |
| § 10 | Section 1.5 | ch1-sec-10 |
| § 11 | Section 1.6 | ch1-sec-11 |
| *§ 12 | Section 1.7 | ch1-sec-12 |

References inside the chapter to §§ 8, 12 and "§§ 6–9" are `xref`s with the printed words
as custom text. Theorems 1–13, S_n1–S_n3 and all corollaries and definitions are renumbered
by PreTeXt on the chapter's block counter (1.1, 1.2, …); the printed numbers are in the
`Original` comments. Plain "Theorem N" references are bare `xref`s (PreTeXt prints
"Theorem 1.x"), as in ch2; corollary references keep the printed words ("Theorem 8, Cor. 3",
"Cor. 1 of Theorem 8", "Cor. 2, p. 25") as custom text.

Other entries pointing here (they now can become `xref`s): notes-and-corrections "Page 22 …
Theorem 9" → `ch1-theorem-9`; "Ex. 3, p. 25" → `ch1-exercise-10-3`; ch7 "Chap. I, § 12" →
`ch1-sec-12`; ch3 "Theorems 11–13, Chap. I" → `ch1-theorem-11` … `ch1-theorem-13`;
ch4 "A 3" → `ch1-assumption-a3`.

## References into other entries

All into the Introduction, which is transcribed, so they are `xref`s with the printed words:
"§ 2, p. 2" (PDF 29) → `introduction-sec-2`; "triple system (1), p. 3" (PDF 30) →
`introduction-table-1`; "system of quadruples (2), p. 6" → `introduction-table-2`;
"§ 3, p. 8" (PDF 30, text and footnote †) → `introduction-sec-3` (the paragraph on points at
infinity has no id of its own); "§ 4" (PDF 31) → `introduction-sec-4`; "(cf. p. 6)" in the
footnote on PDF 31 → `introduction-definition-categorical`.

## Conventions to add (choices the conventions file does not make)

1. **Assumptions A 1–A 3, E 0–E 3′, En, En′**: a narrow `dl` as for the Introduction's Roman
   numerals, titles as printed with the space ("A 1", "E 3<m>'</m>", "En<m>'</m>"), cited
   with `xref text="title"`, also inside the parentheses after theorems ("(A 1, A 2)",
   "(A, E 0)"). The group letters A and E ("Assumptions A and E", "(A, E)") stay plain text.
   The labels are printed in roman, so they are not `\mathsf`.
2. **Theorems S_n1, S_n2, S_n3** (PDF 44–47): `theorem` with title `<m>\mathsf{S}_n1</m>`
   (PreTeXt prints "Theorem 1.x (S_n1)"); references to the whole theorem use
   `xref text="title"`. References to a part ("Theorem S_{n−1}1 b", "S_n1 a", "by e") are
   left as printed text, since most name the induction hypothesis, not a block of the book.
3. **Lettered parts a–f of Theorem S_n1**: `<ol marker="a.">` inside the statement; the
   proof's paragraphs begin with `<em>a.</em>` etc., as printed (italic letters).
4. **Named duality theorems 11–13** (small capitals): `title` in title case, like ch2's
   "The Theorem of Desargues".
5. **Lines of two-column pairs in § 11** (PDF 40–41): one `sidebyside` per printed pair (six
   for the "on" table, eight for assumptions and their duals, one for the plane/bundle
   definitions), following the conventions' two-column rule. Small-capital labels
   ("Assumption A 3.", "Theorem 9, Cor. 4.", "Cor. 2, p. 25.") are plain words with `xref`s.
6. **Starred section and starred exercise** (*12, PDF 43; Ex. *3, PDF 47): the asterisk is a
   footnote mark there; the footnote hangs on the first word of the section / exercise, and
   the star is recorded in the `Original` comment.
7. **Italic statements on their own line in prose** ("Every set of five points …", "Any two
   distinct planes …", "Every line contains two and only two points.") are separate `p`s
   with `em`.

## Judgments for a reviewer (with PDF page)

- PDF 36, proof of Theorem 9: "The plane aA, determined by A and a, … meets a in a point Q
  …, which is on α, since AB is on α. That α and a …" — each a/α read on a tight zoom
  (`zoom/p36x1.png`, `p36x2.png`); the glyphs agree with the sense.
- PDF 33, proof of Theorem 5: "(Case 1).." — a second, fainter dot after the period; taken
  for a speck, one period kept (comment in the source).
- PDF 33, last line: the OCR's "(A 2)" is "(A 3)" on the zoom.
- PDF 43, Theorem 12: after "terminology" the page shows what looks like a period before
  lowercase "when"; read as the comma that Theorems 11 and 13 print at the same place
  (comment in the source).
- PDF 39, Corollary 5 of extension: the S of S_3 is printed as an italic S, not the
  sans-serif S used for three-spaces everywhere else; set as `\mathsf{S}_3` (same symbol;
  comment in the source).
- PDF 38, footnote: "Ei insures the existence of a space of i dimensions" — "Ei" appears
  upright in the print and is kept as plain text, like "En" on PDF 47.
- PDF 39, Ex. 4: the "Definition." of the four-space inside the exercise (small capitals)
  is a plain paragraph beginning "Definition.", not a `definition` block.
- PDF 43: the two paragraphs on Gergonne and on forming duals are in small type: plain `p`
  with a comment (ch10's and ch2's practice).
- Figures are placed after the block whose text cites them (after the theorem for figures
  cited in a proof), since the text wraps around them on the page.
- Reader's pencil circling and underlining (PDF 30, 32, 38, 40, 42, 43) not transcribed;
  comments note where.

## What looks wrong in the original (kept as printed)

- PDF 45 (p. 31), proof of Theorem S_n1 d, last sentence: "there is an S_{r−1} on
  Q_1, Q_2, ⋯, Q_r which, by c, is on both S_r and S_n." The statement d asks for an S_{r−1}
  in common with R_{n−1}, so "S_n" may be a misprint for R_{n−1}. Confirmed on a zoom
  (`zoom/p45d_end.png`) that the page prints S_n.
- PDF 38: "Every set of five points lie on the same three-space" (number agreement), as
  printed.

## Unreadable

Nothing.
