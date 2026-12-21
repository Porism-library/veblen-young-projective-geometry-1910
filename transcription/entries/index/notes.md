# Notes: Index (printed pp. 335–342, PDF 349–356)

## What was done

- The prose comes from `./scan pagetext 349 356`. Every entry and every page number was checked against the page images. The close-ups were used for the verso pages (350, 352, 354, 356). The recto close-ups are cut off at the right, so pages 349, 351, 353 and 355 were read from column zooms in `zoom/`.
- The OCR misreads digits often (3/8, 5/6, 0/6: "1384" for 134, "824" for 324, "188" for 133, "Ex. 6" for Ex. 5). Every number comes from the image, not the OCR. Doubtful digits were zoomed at 450–600 dpi, including 143, 3 and Ex. 13 on PDF 349, 133 on PDF 352 and 273 on PDF 350. In this face the 3 has a flat top and an open left side, which tells it from 8.
- Structure: there is one `p` with a `ul marker="" cols="2"` for each letter group, and one `li` for each printed entry. Page comments `<!-- page N (PDF M) -->` stand where each printed page begins. On p. 338 the comment falls inside the Group entry, which runs over from p. 337.
- `./scan validate`: clean, and every reference has its target.

## Judgments for the reviewer

1. **Page numbers are not links.** Rule 4 asks that page references be `xref`s. In an index, though, every one of the roughly 1,000 numbers is a page reference into another entry. I kept them as printed text, and a comment at the head of the file says that the PDF page is the printed page plus 14. Linking each number to an element on its page would be a separate, mechanical pass. Please decide whether the book wants that.
2. **Layout.** The letter groups are lists with no marker, in two columns (`cols="2"`). There are no letter headings, because the original prints none. Comments name each letter.
3. **Q(P_∞P_xP_0, P_∞P_yP_{x+y}) and Q(P_∞P_xP_1, P_0P_yP_{xy})** (PDF 355, Quadrangular section). The first subscript in each Q is small and heavy, and differs from the x that follows it. I read it as ∞, which matches the scale points P_∞, P_0, P_1 of pp. 141–145. The mark after P_0 in the first Q looks like a period; I read it as a comma. A comment in the file records both readings.
4. **"209 :"** (PDF 351, foot of the right column, Group entry). It looks like a colon, or a semicolon with a worn tail. I kept it as a semicolon, as in every other entry, with a comment.
5. **H₀** is written `\mathrm{H}_0` (PDF 349, 352). Other entries write assumption letters as plain text, such as "(A, E)". Upright H with a math subscript is the closest form. **H(...) and Q(...)** in the index are italic, so they are plain math letters here, not `\mathsf`.
6. **Projectivity sign** written `\barwedge` (PDF 354, 355).
7. **Specks** that are not characters: before "complexes" (Congruence, PDF 350), over the i of "six" (Cross ratios, PDF 351), after "44" (Opposite sides, PDF 353), and between "for," and "164" (Projectivity, PDF 354). Each is noted in a comment and left out.

## Looks wrong in the original (kept as printed; checked on the image)

- "Double pairs of a correlation, 97" (PDF 351). The Correlation entry gives double pairs at 278–281.
- "Simple element of space, 39" (PDF 355). Under Element the index gives "simple, of space, 34".
- "Net of rationality ... theorems on, 87, 88, Exs. 92, 93; ... theorems on, 89–92, Exs. 92, 93" (PDF 353), as printed.
- "Contact, point of, of line of line conic, 112" (PDF 350), as printed.
- "Projectivity ... problem of, 250, Ex. 14." (PDF 354). This is the only entry that ends with a period.

## Conventions to add

- The projectivity sign ⊼ is written `\barwedge` (check this against what ch3/ch4 use).
- Index layout: letter groups as `ul marker="" cols="2"` inside a `p`, one `li` per entry, with page numbers as plain text.

## Renumbered divisions

None.
