# Notes: reye-1910

Th. Reye, *Über die Kongruenz der Hauptachsen eines Komplexbündels.*, printed pages 550–559,
PDF 554–563. The entry runs from the heading at the top of PDF 554 to the place and date on PDF 563.

## What was done

- Pass 1: read all ten pages against the OCR (`./scan pagetext 554 563`) and wrote `manifest.md`.
- Pass 2: wrote `source/entries/reye-1910.ptx`. The prose comes from the OCR, checked line by line against
  zooms at about 300 dpi of every paragraph. Every exponent of ∞ and every symbol was read on the zooms.
  The file has page comments for all ten printed pages.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Not done: the HTML and PDF builds, which the worker and reviewer make.

## Structure

- The numbered articles 1.–29. are `section`s with `<title/>` (`reye-1910-art-1` … `-art-29`), because
  they contain theorems, which a `paragraphs` cannot hold. Under the volume's article numbering they should print as
  1–29. Every citation "(5.)", "(vgl. 4.)", "(1., 2.)" is an `xref text="custom"` with the printed label.
- There are 11 italic statements without a heading, after "Hieraus ergibt sich:", "Also:", "Wir schließen daraus:"
  and the like. They are `theorem`s (standing rule); PreTeXt will number them although the original does not. Articles:
  6, 8, 12, 14, 15, 16, 19, 20, 21, 24, 27. In 15 the statement runs straight on from the number, and the argument after it
  ("Denn …") is plain paragraphs, not a `proof`, since no "Beweis" is printed.
- Inside several statements, references and attributions are set upright in the print: "(11.)", "(14.)", "(22.)",
  "(Sturm*))", "(Waelsch)", "(Waelsch*))", and the semicolon in art. 14. In the build they will be italic with the rest of the
  statement, a typographic difference.
- The place and date ("Straßburg, den 1. Januar 1910.") are in the chapter's `conclusion`.
- Byline "Von Th. Reye in Straßburg i. E." → `<author>Th. Reye</author>`, with the printed byline in a comment.
- There are 5 footnotes (`reye-1910-fn-1` … `-fn-5`), on PDF 554, 555, 558, 559 and 560.

## Displays

The only display in the entry is in the footnote on PDF 560 (Waelsch's equation of the hyperboloids). A `fn` admits no `md`
(validation rejects it), so it is an inline `<m>`, with a comment. A reviewer may prefer another arrangement. The
main text has no displays.

## Judgments for a reviewer

- **Sans-serif capitals** (PDF 555 onward): K (the linear congruence, and the pencil (K)) and A (a point; the surface A⁴)
  are upright sans-serif, written `\mathsf{K}`, `\mathsf{A}`, `\mathsf{A}^4`, as other entries write such capitals.
- **Γ** (Γ, Γ₁, Γ², Γ₁²) is upright and appears to be in the same sans face. It is written plain `\Gamma` (clarity rule).
- **u, v** (PDF 561–563): the infinitely distant lines u and v are italic Latin letters (a pair u, v, used as
  objects, not indices) → `u`, `v`, by the conventions' v/ν rule.
- **η** (PDF 558, 561): a plane, clearly Greek eta.
- **PDF 554, art. 3**: the exponent in "die ∞² Strahlen gemein, welche h rechtwinklig schneiden" is broken in the print
  (a curved top and a foot). Read as 2, which matches the shape and the sense (the lines perpendicular to h). There is a comment.
- **PDF 554, art. 2**: "Stamm" / "komplexe" is split at the line end with no hyphen. Joined as "Stammkomplexe", the
  entry's spelling elsewhere. There is a comment.
- **PDF 556, art. 9**: "von Z³" has an upright Z (wrong font). It is written as the italic Z³ used everywhere else. There is a comment.
- **PDF 556, art. 8**: "für d e n Komplex", with "den" letterspaced → `<em>den</em>`. There is a comment.
- **PDF 556, art. 8**: "(vgl. 1 )" is printed without the period, and kept so.
- **PDF 561, art. 24**: a speck after "A⁴" before "nicht" is not transcribed. There is a comment.
- **PDF 560/561, art. 22**: "(20.,21.)" is printed with no space and kept so.
- "bezw." (often) and "bzw." (once, PDF 557, art. 13) are kept as printed.
- Hyphenated line ends were joined ("Hauptachsen-/kongruenz" → "Hauptachsenkongruenz", "Symmetrie-/ebenen" →
  "Symmetrieebenen", the latter as printed mid-line on PDF 563). The hyphen in "Komplexbündel oder -Büschel" is a real one.
- In the footnotes, the book titles are `pubtitle` (they are upright in the print). Waelsch's paper title is `articletitle`, and
  *Sitzungsberichte der Wiener Akademie* is a `pubtitle`. "„Geometrie der Lage“" keeps its printed quotation marks as `q`
  around the `pubtitle`.
- **PDF 555, footnote**: Study's *Geometrie der Dynamen* is dated "1903" on the zoom (the OCR read 1908).

## Looks wrong in the original (kept as printed)

- PDF 555, art. 5: "der linearen Kongrenz K" (for Kongruenz). Confirmed on a zoom.

## References to other entries

None. The citations of "G. d. L." (Reye's *Geometrie der Lage*), Sturm, Waelsch and others are outside the book, and are plain text.

## Renumbered divisions

None. Sections 1–29 carry the printed numbers.

## Conventions to add

- Upright sans-serif capitals used as point or congruence names (Reye's K, A) → `\mathsf{…}`. The upright Γ of the same face
  → `\Gamma`.
- A formula set on its own line inside a footnote → inline `<m>` with a comment, since `fn` admits no `md`.
- Italic statements without a heading in an article of numbered paragraphs → `theorem`, with the numbered paragraphs as
  `section`s with `<title/>`, since a `paragraphs` cannot contain a theorem.

## Macros

None added.
