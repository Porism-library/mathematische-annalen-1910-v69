# Notes: bilimowitsch-1910

## What was done

- Pass 1: read PDF 590–595 (printed 586–591) with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against page zooms; every display read from 300-dpi zooms,
  doubtful signs at 600 dpi. 31 displays (590: 4, 591: 7, 592: 5, 593: 5, 594: 6, 595: 4),
  equations (1)–(6) numbered, 7 footnotes. The entry begins at its title on PDF 590 (top of
  the page, after the running head) and ends with "Im April 1910." and Stäckel's footnote
  on PDF 595; the next entry begins on PDF 596.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added, no figures.

## Structure (judgments)

- The run-in heads I, II, III (italic) are `paragraphs` with titles "I. Der allgemeine Fall",
  "II. Der Fall P = 0", "III. Der Fall der zyklischen Koordinaten". The numeral stays in the
  title, so nothing is renumbered.
- The two letter-spaced run-in heads "Beispiel." are `example` blocks (as the skill says for
  run-in heads like "Example."). PreTeXt will print "Beispiel 1", "Beispiel 2"; the original
  numbers neither. The first example runs from "Beispiel." (PDF 592) to the end of the
  first-order system on PDF 594 ("… die Ω und t einführen."); the second from PDF 594 to the
  end of the article, but not the date line "Im April 1910.", which is a closing paragraph.
- The display at the foot of PDF 591 (∂Θ/∂q_i′ …, θ_μ = …) runs on to the top of PDF 592
  (1/q₁′ ∂q′/∂q_s = …). It is set as two `md`s in one paragraph so that the page comment
  can sit between them.
- "Petersburg 1903" (PDF 594 footnote): the OCR read 1908. The zoom shows 1903. Likewise
  "Bd. 65" (PDF 595 footnote; the OCR read 66) and "S. 313" (PDF 593; the OCR read 318).
- `pubtitle` used for journals and books: Kiew. Universitäts-Nachrichten, Ges. Werke,
  Report of the British Association, Treatise on Natural Philosophy, A treatise on the
  stability of a given state of motion, Journ. f. Math., Kolossow's "Über einige
  Abänderungen des Hamiltonschen Prinzips" (a book, Petersburg 1903; judged a book, not an
  article), Mathematische Annalen. The article titles (Woronetz, Jacobi, Helmholtz, Stäckel)
  are plain text, as printed.

## Readings to check

- PDF 590, (2): the second line begins with "=" (checked at 600 dpi: a thick bar, the two
  strokes run together, clearly heavier than the minus signs in the first line).
- PDF 591, (4): the last letter of "i = 2, 3, ⋯, n." is badly printed (only a faint
  stroke shows). Read as n, as in the same range under (5). Comment in the source.
- PDF 590: Θ(q_s, q_i′) = T(q_s, q_s′). The second argument of T is printed q_s′ (600 dpi).

## Looks wrong in the original (kept as printed)

- PDF 592, 2T: the second line has "(v₁′ + Ω cos i₁)²" with Ω unprimed, where the first line
  and the rest of the second line have Ω′ (600 dpi). Comment in the source.
- PDF 593, Jacobi's system: the numerators "c sin i₁" and "c sin i" in the v′ and v₁′ lines
  have a small c, but the text then says "wo C eine willkürliche Konstante ist" (600 dpi).
  Comment in the source.
- PDF 593: R = √(½(μk² + μ₁)(U₁ + h − N)) has U₁, where U stands everywhere else.
  Comment in the source.
- PDF 594: 2T = A(…)² − B(…)² + C(…)², with a minus before B (600 dpi). For a kinetic energy
  one would expect +. Comment in the source.
- PDF 593 footnote: "32 meeting" (no ordinal suffix), as printed.

## Faint marks (kept at their sensible reading)

- None other than the n in (4) above.

## Renumbered divisions

None.

## Conventions to add

- Upright capital Greek in formulas (Γ, Π, Δ in this article) written `\Gamma`, `\Pi`, `\Delta`.
- φ is printed in the curly form here → `\varphi`.
- "tg" (tangent) → `\operatorname{tg}`; the word "fonct" in a formula → `\text{fonct}`.
- Letter-spaced run-in head "Beispiel." → an `example` block (unnumbered in the original).
- ν/v followed the conventions: ν for the indices (ν = 1, 2, ⋯, k; a_{νi}; θ_ν; Γ_ν), v for
  Jacobi's coordinate v, v₁ and the subscripts M_v, N_v, M_{v₁}, N_{v₁}.
