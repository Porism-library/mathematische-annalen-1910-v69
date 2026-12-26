# Notes: field-1910

Peter Field, *On the Circuits of a plane Curve. II.*, printed pp. 218–222, PDF 222–226.

## What was done

- Pass 1: read all five pages (image and OCR), wrote `manifest.md`.
- Pass 2: wrote `source/entries/field-1910.ptx` from the heading (mid-page PDF 222, below
  the end of blaschke-1910) to the closing rule on PDF 226 (rosenthal-1910 starts on PDF 227).
  Prose from the OCR, checked line by line against zooms; every formula read from 300–1200
  dpi zooms. Page comments for pp. 218–222. Five figures cropped
  (`assets/field-1910-figure-1..5`) and checked against zooms of the same boxes; Figs. 1–2
  and 4–5 are each set side by side as printed, Fig. 3 (beside the text in the original)
  follows its paragraph.
- Pass 3: `./scan validate` clean, every reference has its target.
- Displays per page, scan / file: PDF 222 2/2, 223 0/0, 224 8/8, 225 5/5, 226 5/5.
- No macros added to `main.ptx`. No divisions; no renumbered divisions.

## Title and byline

- The placeholder had "On the Circuits of a plane Curve, II."; the scan prints a full stop,
  "Curve. II." (zoomed, PDF 222), so the title is now "On the Circuits of a plane Curve. II."
  The table of contents (contents.ptx) has the same wording.
- Byline "By Peter Field of Ann Arbor (U. S. A.)." kept in a comment; `<author>Peter Field</author>`.

## Judgments for the reviewer

1. **PDF 222, "(n ⋝ 4)" in the quoted theorem.** The sign is a > with one horizontal bar
   set *above* it (zoomed at 1200 dpi), not the book's usual ≧ (two bars below). The meaning
   is "greater than or equal" (n − 4 is an index). Written `\geq`, with a comment. A
   reviewer may prefer `\geqq` to match the book's convention for ≧.
2. **PDF 222, exponent of y in (y² + x²).** Too faint to tell 2 from 3 by shape even at
   1200 dpi. Read 2: the curve is of order n (the first product has n − 2 linear factors),
   and the parametric equations below have (m² + 1). Comment in the file.
3. **PDF 224, (m₁ − m)³ for the cusp** against (m₁ − m)² for the double point: zoomed, the
   first prints a 3 (rounded lower bowl), the second a 2 (flat foot). Kept as printed.
4. **ε against e.** The Greek ε (round, `\varepsilon`) is the constant "inserted for
   convenience"; the Latin italic e with subscripts and primes (e₁′, e₂, e₃, e₄, e′ₙ₋₃) are
   the "e's [that] are small positive constants" (PDF 225). The shapes differ in the scan
   (ε is the smaller, rounder letter). Settled by shape and by the text.
5. **Vinculum overlines** such as (a₂² + \overline{m+b₂}²) and (m − \overline{n−2}) are
   the old bracketing bar; kept as `\overline`, reaching as far as printed.
6. **Quoted theorems** (Scott's and Field's earlier ones, PDF 222; the generalized theorem,
   PDF 223) are quotations in italics inside the running text, not set off as theorem blocks;
   transcribed as `<q>` with `<em>` around the words, not as `theorem` elements.
7. **Citations** of Scott (Trans. Am. Math. Soc. 3), Field (Math. Annalen 67, p. 126) and
   Field (Am. Journal of Math., 1904) are inline in the prose: article titles as
   `articletitle`, journals as `pubtitle`, each with an XREF comment "not in this book".
   PreTeXt's `articletitle` adds quotation marks that the original does not print.
8. **"so" and "and" before the displays on PDF 224** are printed to the left of the display
   lines; they are words of the paragraph before each `md`.
9. **"Q ≧ q₁ + q₂, + ⋯ + q_r"** (PDF 223) is printed with two bars under the sign: `\geqq` per
   conventions.

## What looks wrong in the original (kept as printed)

- PDF 223: "Q ≧ q₁ + q₂, + ⋯ + q_r" has a stray comma after q₂; "Q > q₁ + q₂ ⋯ q_r" and
  "q₁ + q₂ ⋯ + q_r = n − 2" lack plus signs. Zoomed; printed so.
- PDF 225: in the p = 2 display for x, the parenthesis in "± (1 − m" before the radical is
  not closed (zoomed at 600 and 900 dpi); the matching display for y prints "(1 − m)".
  Kept as printed with a comment.
- "Prof. Scotts theorem", "Prof. Scotts Paper" (PDF 222, 226): no apostrophe, as printed.

## Faint marks (sensible reading kept)

- PDF 223, "dotted lines at a": a speck over the final d (OCR "dottell"); "dotted".
- PDF 224, y display: a speck over the m of "f₄(m)"; ignored.
- PDF 225, "(7· − m)" in the p = 2 identity: a speck after the 7; ignored.
- PDF 225, x display for p = 2, denominator "(ι − e₁ − m)": the 1 is broken; read 1.

## Conventions to add

- A > with a single bar above it (Field, PDF 222): written `\geq` (see judgment 1).
- Greek ε in this typeface is the round form: `\varepsilon`.
- Vinculum bars over expressions (\overline{n-2}, \overline{m+b}^2) kept as `\overline`.

## Renumbered divisions

None.
