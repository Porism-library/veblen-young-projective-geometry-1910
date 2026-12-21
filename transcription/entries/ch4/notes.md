# Notes: Chapter IV (ch4), printed pages 79-108, PDF 93-122

## What was done

- Pass 1: read the OCR text of PDF 93-122 and every page image. The prepared close-ups of the odd (recto) pages
  are cut off at the right and at the top, so each recto was read instead from three full-width zooms
  (`zoom/pNNNa/b/c.png`). Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch4.ptx`: §§ 30-40 as sections, 29 numbered theorems plus 1', 1'', 28', the
  corollaries, three lemmas, Assumption P, ten run-in definitions, seven exercises divisions and two inline
  exercises, 16 figures cropped from the scan (`assets/ch4-figure-33` ... `48`), 11 footnotes.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted per page against the scan: 95:1, 96:1, 99:2, 101:1, 112:2, 114:2, 115:5, 116:1, 117:3,
  119:4, 120:3, 121:1, 122:1. The file has the same number on each page.
- No macros were added to `main.ptx`.

## Renumbered divisions

The printed sections §§ 30-40 are PreTeXt sections 4.1-4.11:
§ 30 = 4.1 `ch4-sec-30`, § 31 = 4.2 `ch4-sec-31`, § 32 = 4.3 `ch4-sec-32`, § 33 = 4.4 `ch4-sec-33`,
§ 34 = 4.5 `ch4-sec-34`, § 35 = 4.6 `ch4-sec-35`, § 36 = 4.7 `ch4-sec-36`, § 37 = 4.8 `ch4-sec-37`,
§ 38 = 4.9 `ch4-sec-38`, § 39 = 4.10 `ch4-sec-39`, § 40 = 4.11 `ch4-sec-40`.
Other entries cite some of them: ch10 has "§ 40, Chap. IV<!-- XREF: ch4-sec-40 -->", which can now become an xref.
Other entries also cite "Theorem 18, Chap. IV" (`ch4-theorem-18`).

## Conventions to add (choices this entry made that conventions.md does not settle)

1. **Perspectivity sign** (= over a small ∧, the center above it): `\doublebarwedge`, with
   `\overset{O}{\doublebarwedge}` when a center or axis is printed above. The projectivity sign (a bar over a small ∧)
   is `\barwedge`, as ch10 and ch11 already write it. No macro was added; a book-wide macro pair may be wanted.
2. **Sans-serif letters** Q, H, R (quadrangular set, harmonic set, net of rationality, R^2, R_1^2, R^3) and the
   figure F: `\mathsf{...}`, following the convention for S and ch2's `\mathsf{Q}`.
3. **Roman H, E for homologies and elations** (H, H_1, E, E_1) and Π for a collineation: `\mathrm{H}_1`,
   `\mathrm{E}_1`, `\Pi`.
4. **References to corollaries** keep the printed words as custom link text ("Theorem 3, Cor.",
   "Theorem 27, Cor. 5", "Cor. 1"); references to theorems, lemmas and the like are plain xrefs (PreTeXt prints
   "Theorem 4.n"), as in ch10 and ch11. References into ch2 and the Introduction, which are transcribed, are xrefs
   whose custom text is the printed phrase ("Theorem 3′, Chap. II, p. 49", "Ex. 3, p. 52", "§ 2"); references into
   untranscribed chapters (ch1, ch3, ch5, ch6) are printed words with `<!-- XREF: ... -->`.
5. **Type numerals** of collineations ("Type I", "Diagram IV"), printed in italic: `<em>`.
6. **Starred exercises** (*10, *11, *12 of § 39): the star is in the Original comment only, as in ch2 (still an open
   book-wide question from the ch2 review).

## Judgments a reviewer should check

- PDF 93: Theorem 1 is printed in a narrow column beside Fig. 33; here the theorem, then the figure.
- PDF 95, 100, 122: the three paragraphs in small type are marked `<!-- Printed in small type. -->`. In the PDF 95
  one the page sets H_0, A and E in italic; they are written as the book writes assumption names elsewhere
  (`\mathrm{H}_0`, A, E) with a comment.
- PDF 96: the footnote * is printed on the display of the eight permutations; PreTeXt allows no footnote in a
  display, so it hangs at the end of the next sentence, with a comment.
- PDF 95, footnote: "(cf. Theorem 24, Chap. IV)" is an xref to `ch4-theorem-24` keeping the printed words.
- PDF 103: the single EXERCISE at the end of § 33 is an exercises division titled "Exercise".
- PDF 104, 112: the perspectivities `SC_1B_1A_1 ... SC_2B_2A_2` (Lemma of § 34) and `[a] ... [b] ... [c]`
  (proof of Theorem 22) are set in the line of text, not on lines of their own, so they are inline.
- PDF 109: the italic restatement of Theorem 17 with (A, E, P), set as a paragraph of its own without a heading,
  is a `theorem` (standing rule); PreTeXt gives it a number the page does not print. The italic restatement of
  Theorem 6 on PDF 97 runs inside a sentence, so it stays `<em>`.
- PDF 109: the small-capitals line "AN ASSUMPTION OF PROJECTIVITY:" is a paragraph; the assumption itself is an
  `assumption` titled P.
- PDF 109: footnote † on the title of Theorem 17 hangs on the first word of the statement (no footnote in a title).
- PDF 110: Lemma 2 prints two readings stacked (four/five, a plane/space, three/four, line/plane,
  the plane./space.). Each pair is a `\genfrac{}{}{0pt}{}{\textit{...}}{\textit{...}}` in the sentence. Check it
  renders in both outputs.
- PDF 110: the proof of the Corollary of Theorem 17 is headed "Proof." on the page and is a `proof` of the
  corollary.
- PDF 115: Theorem 24's statement and proof set the words "we have also", "implies", "which is the inverse of"
  at the left of the formulas; they are `\text{}` in an aligned `md`. Theorem 24 prints no assumptions.
- PDF 117-118: Theorems 28 and 28', their Definitions, and the two Corollaries are printed in two columns; here
  one after the other. The proof of Theorem 28 comes after both Definitions, so it is a detached `proof` with
  `@ref`.
- PDF 119: Exercise *10 has parts (a), (b), (c), set as `task`s.
- PDF 119, Ex. 6: the faces of the first tetrahedron read as Greek α (the glyph has no hook at the top and matches
  the β beside it in weight and slant; the italic a of "a line a" in Ex. 10 has a different shape). Zoom:
  `zoom/p119-ex6.png`. A reviewer should confirm.
- PDF 121: the two single EXERCISEs inside § 40 are inline exercises (text follows them), as in ch2.
- PDF 122: the small-type paragraph after the table of Ex. 2 ("In accordance with the results of this exercise ...")
  is kept inside Exercise 2, since an exercises division can end only with exercises.
- Theorem statements: the assumption lists (A, E), (A, E, P), (A, E, H_0, P) stay inside the statement, as in ch2.
  Several items print no list (Corollaries of Theorems 7, 8, 21, 28, 28'; Lemma 1; Theorems 24, 29): none added.

## Figures

All 16 are crops of the scan, not redrawn. Figs. 41 (PDF 104) and 44 (PDF 112) share their top band with the end of
the theorem statement printed beside them, and the rectangular crop keeps those words (cutting them would cut the
drawing); each description says so. Figs. 34/35 and 42/43 are pairs printed side by side, cropped separately.

## Faint or damaged marks (kept at the sensible reading)

- PDF 117, Theorem 27, Cor. 3: "projectivity" has a damaged o that looks like a d ("prdjectivity"); transcribed
  "projectivity" with a comment. Zoom: `zoom/p117-projectivity.png`.
- PDF 112, display in the proof of Theorem 21: a speck under the C of `A'B_1'B''C`; read as C.
- PDF 107, 116: pencil parentheses, underlining and circling by a reader (§ 35, § 37 heading, § 38 heading) are
  not part of the text.

## What looks wrong in the original (kept as printed)

- PDF 99, proof of Theorem 8: "R(ABC) = R(ABK) = R(AMK) = R(KLM)" (zoom `p99-AMK.png`); the chain would read more
  naturally with L in the third net, but it is not wrong as it stands, and it is kept.
- PDF 116, proof of Theorem 25: "Q_4Q_2 through P_13, Q_3Q_2 through P_14" (the order of the subscripts is reversed
  compared with the other four sides); kept.

## OCR errors corrected from the image (not misprints)

"Ex. 8, p. 52" (OCR) is "Ex. 3, p. 52" on PDF 98 and PDF 113; "Assumptions 4 and E" is "A and E"; "set of potnts",
"wnique", "ative", "seriain", "Lüroth" ("Liiroth"), "Encyklopädie" ("Encyklopidie"), "coördinates", "rôle" ("réle"),
"identical" ("identiéal"), "Assumption H," is H_0, and the theorem number "Theorem 7" ("Theorem’") on PDF 99.
