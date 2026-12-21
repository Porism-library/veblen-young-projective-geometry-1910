# Manifest: ch11, Chapter XI, Families of lines

Printed pages 298–334, PDF pages 312–348. The chapter begins at the top of PDF 312 with
the heading CHAPTER XI* / FAMILIES OF LINES and ends at the foot of PDF 348 (Exercises of
§ 111). The Index begins on PDF 349.

## 1. Front matter

None. The chapter heading carries a footnote (*), "All the developments of this chapter
are on the basis of Assumptions A, E, P, H0. But see the exercise on page 261."
It is hung on the first words of § 103 (PreTeXt allows no footnote in a title).

## 2. Divisions

| printed | PDF pages | element | xml:id |
|---|---|---|---|
| 103. The regulus | 312–314 | section | ch11-sec-103 |
| Exercises (1–6) | 314 | exercises | ch11-exercises-103 |
| 104. The polar system of a regulus | 314–318 | section | ch11-sec-104 |
| Exercises (italic note, 1–16) | 317–318 | exercises | ch11-exercises-104 |
| 105. Projective conics | 318–325 | section | ch11-sec-105 |
| Exercises (1–4) | 325 | exercises | ch11-exercises-105 |
| 106. Linear dependence of lines | 325–326 | section | ch11-sec-106 |
| 107. The linear congruence | 326–333 | section | ch11-sec-107 |
| Exercises (1–5) | 333 | exercises | ch11-exercises-107 |
| 108. The linear complex | 333–340 | section | ch11-sec-108 |
| Exercises (1–16) | 340 | exercises | ch11-exercises-108 |
| 109. The Plücker line coördinates | 341–343 | section | ch11-sec-109 |
| Exercise (one, unnumbered) | 343 | exercises | ch11-exercises-109 |
| 110. Linear families of lines | 343–345 | section | ch11-sec-110 |
| 111. Interpretation of line coördinates as point coördinates in S5 | 345–348 | section | ch11-sec-111 |
| Exercises (1–10) | 348 | exercises | ch11-exercises-111 |

§ 106 and § 110 have no exercises. PreTeXt numbers the sections 11.1–11.9.

## 3. Numbered items

Theorems 1–31 (with 4' and 5'), all `theorem`, ids `ch11-theorem-N` (`-4prime`,
`-5prime`). Theorems 13 and 20 are printed "THEOREM n. DEFINITION." (title "Definition");
Theorem 21 "(SYLVESTER'S THEOREM*)" (title "Sylvester's theorem", footnote moved into the
statement); Theorem 22 "DEFINITION OF NULL SYSTEM" (title).

Corollaries (all `corollary`):
- to the definition of pole/polar, p. 302: ch11-corollary-tangent-plane-polar
- of Theorem 9, p. 302: ch11-corollary-9
- Corollaries 1, 2 of Theorem 11, pp. 307–308: ch11-corollary-11-1, ch11-corollary-11-2
- of Theorem 14, p. 315: ch11-corollary-14
- to the definition of a regulus of a congruence, p. 318: ch11-corollary-regulus-in-congruence
- of Theorem 24, p. 325: ch11-corollary-24
- Corollaries 1, 2, 3 of Theorem 25, p. 325: ch11-corollary-25-1/2/3
- of Theorem 27, p. 328: ch11-corollary-27
- Corollaries 1, 2 of Theorem 31, pp. 330–331: ch11-corollary-31-1/2

Unnumbered definitions (`definition`): regulus (299), conjugate reguli (299), quadric
surface (301), pole/polar (302), polar and conjugate lines etc. (303), linear dependence
(311), linear congruence and complex (312), kinds of congruence (315), regulus of a
congruence (318), polar with regard to a complex (325).

Displayed equations with printed labels (each restarts in its section; hand-labelled with
`\tag`): § 109 (1) ch11-eq-109-1; § 110 (1) ch11-eq-110-1, (2) ch11-eq-110-2; § 111 (1)
ch11-eq-111-1, (2) ch11-eq-111-2, (3) ch11-eq-111-3.

Figures 108–115: ch11-figure-108 … ch11-figure-115 (no captions; label only).

Exercises: ch11-exercise-SECTION-N.

## 4. Numbering

The book's publication file: chapter-prefixed blocks and figures. Theorem n of the
original is not Theorem 11.n in the build (definitions, corollaries and the primed
theorems share the counter); the printed number is in each `Original` comment.

## 5. Macros and notation

No new macros. `\barwedge` for the projectivity sign (pp. 322, 324); `\mathsf{S}`,
`\mathsf{C}`, `\mathsf{K}` for the sans-serif sets of § 108, `\mathsf{S}_n`,
`\mathsf{L}_4^2` in § 111 (conventions: sans-serif capitals); `\mathrm{I}` for the
involution I (roman); `\Pi` for the collineation; `\mathrm{K}_2`, `\mathrm{K}_n` for
Propositions K; `\bar{A}`, `\bar{\bar{A}}` for the barred points of the proof of
Theorem 11; `\mathrm{IV}`, `\mathrm{V}` as superscripts (pp. 344–345).

## 6. Bibliography

Footnote citations only (Sannia; Rohn and Papperitz; Comptes Rendus; Möbius in Journal für
Mathematik; Bocher; Klein in Mathematische Annalen). Kept inline as printed.

## 7. Figures

| fig | PDF page | crop (pt: x y w h) | width |
|---|---|---|---|
| 108 | 312 | 47 166 112 210 | 37% |
| 109 | 319 | 18 148 282 246 | 92% |
| 110 | 321 | 134 104 180 174 | 59% |
| 111 | 323 | 26 96 268 228 | 88% |
| 112 | 328 | 82 284 247 152 | 82% |
| 113 | 330 | 74 110 252 172 | 83% |
| 114 | 335 | 36 208 260 166 | 86% |
| 115 | 336 | 72 125 252 164 | 83% |

Text block about 303 pt wide. Crops include the printed "FIG. n" label where it sits
inside the drawing's box (109, 111).

## 8. Render risks

`\barwedge` (AMS); `vmatrix`; `aligned` inside a tagged `md`.

## 9. Unreadable

- PDF 342, q14 determinant: subscript of the lower-left v is a blot; v_1 supplied.

## 10. Looks wrong in the original (kept)

- PDF 333: "the congruence b'e'd'e'" (c' expected).
- PDF 337: no period after "not in S" before "To do so".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a 1910 book).
