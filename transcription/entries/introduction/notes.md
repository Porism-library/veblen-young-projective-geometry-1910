# Notes: Introduction (printed pp. 1-14, PDF 15-28)

## What was done

- Pass 1: read the OCR text of PDF 15-28 and every page at about 286 dpi (two zooms
  per page; the supplied close-ups cut off the right edge of the text block, so whole-width
  zooms were made instead, in `zoom/pNNNa.png`, `pNNNb.png`; PDF 24 in four bands).
  The manifest is in `manifest.md`.
- Pass 2: `source/entries/introduction.ptx`, prose from the OCR checked line by line
  against the zooms, and all mathematics read from the zooms.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Figures: Fig. 1 cropped from PDF 19 (`./scan crop 19 162 165 158 108 1`), Fig. 2 from
  PDF 27 (`./scan crop 27 40 163 262 153 2`). Both crops were checked by eye: no text, no
  stray marks, and nothing of the figures cut off. Neither figure has a caption beyond
  "Fig. n", so `caption` is empty. Each has a `description`.
- No macros were added to `main.ptx`.

## Counts (from the file)

- 5 sections (§§ 1-5), 7 assumptions (narrow `dl`), 4 theorems, 1 definition, 2 figures,
  13 footnotes.
- 11 displays, as on the pages: PDF 17: 1 (Table (1)), PDF 18: 1 (Table (1')), PDF 20: 1
  (Table (2)), PDF 23: 2, PDF 24: 4 (including (1)), PDF 25: 2.

## Renumbered divisions

PreTeXt numbers these sections within the chapter. Their printed numbers run through the whole volume.

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1 | Section 1 of the Introduction chapter | introduction-sec-1 |
| § 2 | Section 2 | introduction-sec-2 |
| § 3 | Section 3 | introduction-sec-3 |
| § 4 | Section 4 | introduction-sec-4 |
| § 5 | Section 5 | introduction-sec-5 |

Other entries that cite "§ 2" and so on should point to these ids. The Introduction is a
`chapter`, the root element the job sets, so PreTeXt numbers it as chapter 1. Chapter I
of the book then becomes chapter 2, and so on. That is a decision for the whole book, and
not for this entry.

The Introduction's assumptions I-VII are `dl` items `introduction-assumption-1` ... `-7`,
with the Roman numerals as titles. They are cited with `xref text="title"`.

## Judgments for the reviewer

- **The book's title above the heading** (PDF 15): "PROJECTIVE GEOMETRY" is printed above
  "INTRODUCTION". It is the book's half-title, so it is left out, with a comment.
- **Assumptions I-VII** (PDF 16-17): set as a narrow `dl` with the numerals as titles
  (scans.md), inside a paragraph that begins "Assumptions:". That heading is printed in
  small capitals. The statements are italic, so they are in `em`.
- **Four unnumbered italic theorems** (PDF 17, 18): marked up as `theorem` blocks
  (standing rule), so PreTeXt adds a heading and a number. The printed parenthesis naming
  the assumptions, e.g. "(Assumptions I, II)", is upright in the print, but inside the
  statement it comes out italic.
- **The italic definition of "categorical"** (PDF 20): this is a paragraph of its own,
  introduced by "the following fundamental notion:", so it is a `definition`. The italic
  definition of "consistent" (PDF 17, "Thus, in general, ...") stays as `em` inside its
  paragraph, because the paragraph begins with upright words. The italic sentences on
  PDF 15 ("The starting point ...") and PDF 28 ("projective geometry is concerned ...")
  are likewise `em`.
- **Tables (1), (1'), (2) and equations (1)** (PDF 17, 18, 20, 24): numbered displays
  (`number="yes"`), following the rule for books, with the printed labels in `Original`
  comments. PreTeXt will number them 1.1, 1.2, 1.3, 1.4 (assuming the Introduction is
  chapter 1). The printed (1') is therefore not kept as a label. The tables are `array`s
  inside `md`. References to them are plain `xref`s.
- **Dots above the first row of Table (1')** (PDF 18): there are dots over A, B, C, E, F
  and G, but none over D, and they sit at uneven heights. They are not in Table (1) or
  (2), so I took them for a reader's pencil marks and did not transcribe them. There is a
  comment in the file, and the zoom is `zoom/dots1prime.png`. Please confirm.
- **Two-column pairs** (PDF 21, 22): "A point lies on a line. / A line passes through a
  point.", "A point is *on* a line; / A line is *on* a point", and propositions 1 and 1'
  are each set as a `sidebyside` of two `p`. The propositions have ids
  (`introduction-proposition-1`, `-1prime`), and "propositions 1 and 1'" and
  "Proposition 1" link to them with `text="custom"`.
- **References to figures and to Table/System numbers** are plain `xref`s, so PreTeXt
  supplies its own word and number ("Figure 1.1" for the printed "fig. 1").
- **"cf. Chaps. VI, VII"** (PDF 23, footnote): these are `xref`s to `ch6` and `ch7`,
  showing the printed numerals as custom text.
- **Raised period after a fraction** (PDF 24, "n = z/d ·"): this is the old way of setting
  a period after a built-up fraction, so it is transcribed as a period. The inline
  fractions in that sentence are `\dfrac`, as printed.
- **Two-line systems** (PDF 23, 25, 24): aligned at "=" as printed. The four equations for
  x_1 ... x_4 are set in two rows of two, as printed.
- **Line-end hyphenation**: "non-" / "parallel" (PDF 22) is joined as "nonparallel". The
  entry has no other instance of the word, and it prints "noncategorical" (PDF 20) solid.
  "self-evident", "one-to-one" and "three-dimensional" are hyphenated in mid-line and keep
  their hyphens. "m-class" keeps its hyphen at the line end on PDF 19, since it is printed
  hyphenated everywhere.
- **Titles in footnotes**: these are `pubtitle`, though printed in roman type: *The
  Principles of Mathematics*, *Les principes des mathématiques*, *Grundlagen der
  Geometrie*, *Verhandlungen d. III. intern. math. Kongresses zu Heidelberg*,
  *L'Enseignement mathématique*. "Geometrie der Lage" (PDF 28) is the name of a science,
  not the title of a book, so it is `em`.
- **Sans-serif S**: written `\mathsf{S}` throughout, including S', S_1 and S_2. No macro.
- **The plane π** (PDF 27): the glyph is the Greek π, as the survey describes for planes.

## Looks wrong in the original (kept as printed)

- PDF 20 (p. 6): "plane geom-" / "try", i.e. "geomtry". The zoom confirms the print
  (`zoom/p020a.png`). It is kept, with a comment.

## OCR errors corrected (not the printer's)

"from." → "from" (PDF 15); "ie." → "i.e." (PDF 15); "IL. Jf" → "II. If"; "VIT" → "VII";
"7A", "AB7TD" → TA, ABTD (PDF 19); "47e they" → "Are they"; "tsomorphic" → "isomorphic";
"distinet" → "distinct" (PDF 22); "oecur" → "occur" (PDF 21); "@ priori" → "a priori";
"codrdinates" / "coérdinates" → "coördinates"; "PROJLCTIVE" (running head, not
transcribed). The mathematics on PDF 18, 20 and 24-25 was read from the zooms, not from
the OCR.

## Conventions to add

- The class S of the Introduction (and any sans-serif capital) is written `\mathsf{S}`.
- Assumptions with Roman-numeral labels are a narrow `dl` with numeral titles, cited with
  `xref text="title"`. A range "I-VII" is written as two `xref`s joined by `<ndash/>`.
- A display of a table of symbols (Veblen-Young's numbered tables) is an `md` holding an
  `array`.

## Unreadable

Nothing.
