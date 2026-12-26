# Notes: zindler-1910

Entry: Zindler, "Bemerkungen zum Berichte des Herrn Sannia …", printed pp. 446–448
(PDF 450–452), with the editors' "Zusatz der Redaktion", which is printed under the
article and ends on PDF 452. Transcribed in full from the article heading to the end of
PDF 452 (nothing else follows on that page; riesz-1910 begins on PDF 453).

## What was done
- Pass 1: read the three page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked against zooms of every paragraph; all mathematics read
  from 300/600-dpi zooms. Page comments for pp. 446, 447, 448.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count: PDF 450: 2, PDF 451: 1, PDF 452: 0. The file has the same.

## Judgments for the reviewer
1. **PDF 450, line "𝔲² = du² multipliziert"**: the first letter is upright and heavy, with
   pointed strokes, plainly unlike the italic *u* of *du²* beside it and unlike the roman u
   of the prose. I read it as Fraktur 𝔲 (`\mathfrak{u}^2 = du^2`). The OCR reads "u²".
   **Please check this against the scan** (zoom `zoom/p450d.png`). The "=" may be a "−"
   (Zindler's denominator), but at 600 dpi it shows two bars, so it is kept as "=".
2. **PDF 450**: the superscript of 𝔲² is a little blurred and could be taken for a 3. Read as 2.
3. **PDF 451**: "(bei ihm p₁, p₂ …)": lowercase italic p with subscripts, as printed.
4. **PDF 451**: "R, S, T durch −D, −D′, −D″" (with no 2 before D′, unlike "−D, −2D′, −D″" a few
   lines higher up). Both kept as printed; this is not a misprint, because the two lines say
   different things.
5. **Zusatz** (PDF 451): an unnumbered centred heading in spaced type → a `paragraphs` with a
   title (the final period dropped; „Bemerkungen“ as `<q>`). Its items "1)" and "2)" are an
   `ol` with marker "1)". The closing paragraph "Mit diesen Bemerkungen …" follows the list
   inside the same `paragraphs`.
6. External references (Sannia's Bericht in Math. Ann. 68: S. 411, S. 416, § 7) carry
   `<!-- XREF: …, not in this book -->` comments. Zindler's own page and equation numbers
   ("S. 84", "(46)", "(52)", "(53a)", "§ 22") refer to his book *Liniengeometrie* II and are
   plain text.
7. Journal titles "Jahresb. d. Deutschen Math.-Vereinigung" and "Jahresbericht der D. M.-V."
   are `pubtitle`. "dieser Annalen" is left as plain text.

## Looks wrong in the original
Nothing confirmed.

## Renumbered divisions
None.

## Conventions to add
- None needed. (Fraktur lowercase is written `\mathfrak{…}`, as the existing 𝔐 rule already does.)
