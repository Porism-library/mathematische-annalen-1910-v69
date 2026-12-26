# Notes: lichtenstein-1910

Leon Lichtenstein, "Über das Verschwinden der ersten Variation bei zweidimensionalen
Variationsproblemen.", printed pages 514–516 (PDF 518–520). The article begins at the top of
PDF 518 (Holmgren ends on PDF 517) and ends on PDF 520 (Hafen begins on PDF 521), so no page is
shared with a neighbour.

## What was done

- Pass 1: read the three page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against 300-dpi zooms; every display read from
  zooms (286–400 dpi, and 600–1200 dpi for the footnote page numbers and for one sign on PDF 520).
  Page comments for 514, 515, 516. Two footnotes, 12 numbered displays (`number="yes"`, as they
  run 1–12), 3 unnumbered displays.
- Displays per page, checked against the file: PDF 518: 2; PDF 519: 8 (7 numbered + the display
  defining N₁, N₂); PDF 520: 5 ((10), (11), (12), δJ = 0, and the three-line closing display).
- Pass 3: `./scan validate` is clean; every reference has its target.
- No macros added, no figures.

## Judgments for the reviewer

1. **PDF 520, closing display, start of line 2.** The sign before the second line's ∬ prints as
   a single thick bar. At 1000–1200 dpi it is as tall as the "=" of (10) and of line 3 of the same
   display, and much thicker than the minus in (10) ("= −"). I read it as "=" with its gap filled
   by ink; the mathematics agrees (the first difference equals δJ + ½∬…). There is a comment at the
   place. If it is meant to be read as a minus, change `=` to `-` in that `mrow`.
2. **PDF 519, footnote *).** I read the page numbers as "[S. 127—223], S. 133" at 600 dpi. The OCR
   gave "1228" and "138". The 3s look like the 3 of "223" and not like an 8, but the type is worn.
3. **Brace displays (10) and (11)**, PDF 520: each is one `md` holding `\left\{ aligned \right.`
   with one number, as the page sets them (two lines, one label), and as other entries of the book do.
4. **Closing display, PDF 520**: three `mrow`s, with the 2nd and 3rd lines indented by `\qquad`
   to copy the printed indent. It is unnumbered, as on the page.
5. **Double integrals** with T set beneath: `\iint\limits_T`. (1) prints no T under its integral,
   and none is added.
6. ε is the round form: `\varepsilon`. ξ, η are clearly Greek.
7. The Petrini article title is `<articletitle>`, which PreTeXt may set in quotation marks; the
   page prints it without them. "Comptes Rendus" and "Journal de Mathématiques" are `<pubtitle>`.
8. Byline "Von Leon Lichtenstein in Charlottenburg." → `<author>Leon Lichtenstein</author>`, with
   the printed byline in a comment. The closing "Charlottenburg, den 13. Mai 1910." is a plain
   paragraph, as in other entries.

## Looks wrong in the original

Nothing confirmed. OCR slips fixed from the image (they are not misprints): "Runde" → "Rande",
"Varistionsprobleme" (running head, left out anyway).

## Unreadable

Nothing.

## Renumbered divisions

None (the article has no divisions).

## Conventions to add

- A double integral with its domain set beneath the sign: `\iint\limits_T` (other entries already
  use `\iint\limits`).
