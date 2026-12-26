# Notes: schweitzer-1910

A. R. Schweitzer, "On the Genesis of the Middle Product in Grassmann's Extensive Algebra.",
printed pages 580–585, PDF 584–589. In English.

## What was done

- Pass 1: read all six pages from the images, with the OCR beside them; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/schweitzer-1910.ptx`. The prose comes from the OCR, checked line by line against 300-dpi zooms. All the mathematics was read from zooms, at 450–600 dpi for the primes in (4) and (5), the sign in property 2°, and the subscripts in 3°.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per PDF page (scan = file): 584: 1, 585: 5, 586: 3, 587: 8, 588: 4, 589: 4.
- No figures, no new macros, and `main.ptx` is unchanged.

## Structure

- §§ 1–3 are `section`s with an empty title. PreTeXt numbers them 1–3, the same as the print, so no division is renumbered.
- Equations (1)–(10) are `number="yes"`; they run straight through the article.
- Lemma I and Lemma II are `lemma`s with the titles "I" and "II".
- Properties 1°, 2°, 3° (PDF 588) are paragraphs that begin with the printed label (`1<degree/>.`) and have the ids `schweitzer-1910-prop-1..3`. The later references "property 1°" and "property 3°" (PDF 589) are `xref text="custom"` to them.
- Nine footnotes. Footnote **) on PDF 584 has two paragraphs; they are joined, since a `fn` cannot hold a `p`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 585, § 2, first line: "let E₁, E₂ he perpendicular" ("he" for "be").
- PDF 585, footnote **): "the invariance of the fonction".
- PDF 586, footnote *): "Cf. Grassman" (one n).

## Judgments for the reviewer

- PDF 584, footnote **): in Clifford's quotation, "first place" and "products" are faded almost to nothing. What traces remain fit those words, and the sentence needs them. They are transcribed with a comment.
- PDF 588, property 2°: the sign between the two Q's is a × drawn with curved strokes. It is written `\times`.
- PDF 588 property 1°, and PDF 589 "r₁ ≠ r₂" and the subscript `r_1 \neq r_2`: the sign is printed like +. It is read as `\neq` under the conventions, because a relation is meant.
- PDF 588 and 589: the subscript in `Q(Y_I X)` and `Y_I = σ(...)` reads as an italic capital I at 600 dpi. It is written `Y_I`, which a reviewer might check against `Y_l`.
- PDF 588, property 3°: the subscripts on the second line, Q(E_{r₃}E_{r₄}), are blurred. They are read as r₃, r₄, which agrees with the line above ("complement of [E_{r₃}·E_{r₄}]").
- PDF 589, (10): the brackets in `[YX] + [Y|X]` are worn at the top and look like lower corners (⌊). They are read as ordinary square brackets, as in (9).
- PDF 589: `Y_o`, `X_o` has a small round subscript. It is written `Y_0`, `X_0` (zero).
- PDF 586: there is a dot after the matrix II₃, read as the full stop that ends the sentence. The extra space between the 2nd and 3rd columns of the type matrices is typography and is not kept.
- ρ is printed in the curly form and written `\varrho`; ε is written `\varepsilon`. In (2), (3)–(7) and elsewhere the index letters ν are Greek (constants ν, ν′, ν″ next to λ, μ, ω). This follows the conventions' v/ν rule.
- In (2) the subscripts are written `x_{a^{(1)}}` and so on, as the page sets them (an index carrying a superscript).
- (2): the spacing between coefficient and variable in the first two lines (`\lambda\ x`, `\lambda'\, x`) imitates the print's alignment. It is typographic only.

## Conventions to add

- Grassmann's inner product `[a|b]` is written `[a \mid b]`.
- Paragraph labels with a degree sign (1°, 2°) are written `1<degree/>`, never U+00B0. Validation warns about U+00B0.

## Renumbered divisions

None.
