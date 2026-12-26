# Notes: bernstein-1910

Serge Bernstein, *Sur la généralisation du problème de Dirichlet. (Deuxième partie.)*,
printed pages 82–136, PDF 86–140. File: `source/entries/bernstein-1910.ptx`.

## What was done

- Read the job file, the skill (SKILL.md, scans.md, pitfalls.md, identifiers, block classes, numbering),
  the book's conventions and the finished Koebe entry for house style.
- Pass 1: manifest in `manifest.md`.
- Pass 2: every page was read in two zooms at ~300 dpi (top and bottom halves) next to the OCR text, and the dense
  places were read again at 600–900 dpi. The prose comes from the OCR, corrected word by word against the
  zooms (the OCR of this article is poor: accents, ligatures, all mathematics). All mathematics was read from the zooms.
- Pass 3: `./scan validate` is clean and every reference has its target.
- Page comments: 55, one per printed page 82–136.
- No macros added to `main.ptx`. No figures.

## Structure and numbering

- The opening paragraphs (PDF 86) are an `introduction`; chapters I–IV are `section`s; §§ 1–22 (numbered straight
  through the article) are `subsection`s with empty titles and ids `bernstein-1910-art-N`. Every reference to a §
  is an `xref` with the printed text.
- Equation labels are irregular (restart of (1) in § 1, (2)/(3) in chapter III, many labels printed twice,
  (35) before (34), (40) before (39)), so every label is written by hand with `\tag` and no display has
  `number="yes"`. Labels printed twice have ids ending `-again`. A reference goes to the occurrence it most
  plausibly means: "(14)" to the first (14) (PDF 99); "(23)" in §§ 13–14 and later to the (23) of PDF 115
  (the proved form); "(17)" on PDF 103 to the second (17) (PDF 102); "(2)" in chapter III to F(...)=0 (PDF 119).
  Reviewer: check these choices.
- "(<m>1^bis</m>)" labels are `\tag{$1^{\text{bis}}$}`, and references to them are `xref`s whose custom text holds
  `<m>1^{\text{bis}}</m>` (this validates).
- Lettered theorems A, B, C are `theorem`s titled "A", "B", "C"; PreTeXt adds its own number (the build shows
  e.g. "Theorem 5 (A)"). The four unnumbered "Lemme" and two unnumbered "Théorème" are `lemma`/`theorem` blocks
  (standing rule), so PreTeXt numbers them although the original does not.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. (chapter) | section 1 | bernstein-1910-chapitre-1 |
| II. | section 2 | bernstein-1910-chapitre-2 |
| Chapitre III. | section 3 | bernstein-1910-chapitre-3 |
| IV. | section 4 | bernstein-1910-chapitre-4 |
| § 1 – § 22 | subsections (1.1–1.4, 2.1–2.9, 3.1–3.7, 4.1–4.2) | bernstein-1910-art-1 … art-22 |

The article never cites a chapter by number except "la fin du ch. II" (PDF 128), "chapitre précédent", left as words.

## Page references inside the entry

- "p. 106 du présent travail" (fn, PDF 87) → `bernstein-1910-modules-trigonometriques` (the § 10 paragraph defining
  the trigonometric modulus, printed p. 106 = PDF 110).
- "la page 103" (PDF 109) → `bernstein-1910-p-fonction-w` (paragraph on the function W, pp. 102–103).
- "la page 104" (fn, PDF 112) → `bernstein-1910-p-rho-minore` (the bound ϱ > ϱ₁/2m, PDF 108).
- "pages 90 et 127", "page 127" (fn, PDF 138) → `bernstein-1910-p-fz-positif` (end of § 4, the remark f'_z > 0,
  PDF 94) and `bernstein-1910-theoreme-19` (theorem of § 19, PDF 131).

References outside the book (Math. Ann. 59 and 62, pages 253, 260, 264, ch. 3 inequality (36), formulas (16))
are printed text with `<!-- XREF: ...; not in this book -->`.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 87, fn **: "on bien p. 106" ("on" for "ou").
- PDF 88: "depend" without accent.
- PDF 90: a stray mark like a small raised ζ after the first a₁ of the numerator (a₁e² − 2b₁de + c₁d²);
  read as a₁e², with a comment.
- PDF 90: "géometrie".
- PDF 92, (5): bracket opens "[1 + log u + αa)" with no "(".
- PDF 96: "∂x₁/dy" (d, not ∂) in the second line of the computation of ∂P/∂x.
- PDF 100: lower-case "ct" in ∬z(Ar+2Bs+ct); "B'²" without subscript in the bound for |z(A'_x p + …)|.
- PDF 102: (∂²z₁/∂x²)² where the sense needs (∂²z₁/∂x∂y)² (broken ∂).
- PDF 104 fn: "reelle" (no accent visible). PDF 105: "circonference" (no accent visible); "limites supérieurs".
- PDF 105: x₁ + iy₁ = (x₁' + iy₁')^{H+iG} (on PDF 97 the same relation reads (x₁' + iy₁')e^{H+iG}).
- PDF 107: "l'éqation".
- PDF 108: y₁ = ∂y₁/∂y · x + ∂y₁/∂y · y (first coefficient should be ∂y₁/∂x).
- PDF 110: in (9 bis) reprinted, "2D ∂z/∂y"; in the definition of {z}_{ab}, no closing bar after B_n(ϱ₁).
- PDF 111: "k }M}_{0,1}" (reversed brace).
- PDF 113: "l'équation (18)" where (10) is meant; left as plain text, not linked.
- PDF 115: "inégatités" (letter after "a" shows a cross-stroke; could be a damaged l — reviewer may check).
- PDF 117: "inégaltités".
- PDF 121: subscript "R₁' s₁'" in [A_n]^{(0,1)}.
- PDF 122: "|∂³z/∂θ³|" where the sense suggests ∂ϱ³ (∂³z/∂θ³ is listed among the known derivatives just after).
- PDF 124: in Y, the brackets "[(…)]" around the first term, lower-case c'_z, and p₁²q (no subscript) in the second bracket.
- PDF 126: α (not α²) before G_(3) in the second equation.
- PDF 131: "[1 + α(A − 1)]r + 2αBs + [1 + α(C − 1)] = 0" with no t; "zD_z" without prime in the first line.
- PDF 132: "2d ∂u/∂y" (should be ∂u/∂x).
- PDF 136: "éxistence". PDF 137: "de de M. Schwarz" across the line break.
- PDF 139: "ou peut compléter" ("ou" for "on"); the parenthesis of the conditions after (2) is not closed.

## Judgments for the reviewer

- PDF 119 (and 135, 136, 139, 140): the second factor of the condition "F'_r F'_? ≦ 0" has a tiny blurred subscript;
  read as z (as in f'_z ≧ 0 on PDF 88, F'_z > 0 on PDF 94). In "F'_r F'_t − (F'_?)²" (PDF 136, 139) the subscript
  is read as s.
- PDF 91: the 0 in ∂u₁'/∂ϱ ≦ 0 is set in a taller, rounder figure, like a capital O; read as 0.
- PDF 100, 124: subscripts of A', B', C' (x vs z) read from the sense of the integration by parts where the glyph
  was ambiguous (A'_x, B'_y, B'_x, C'_y on PDF 100; A'_x, A'_z p … on PDF 124).
- PDF 117: several normalised-module subscripts print R₁ or r₁ without the prime (worn type); written R₁' r₁'
  throughout, with a comment.
- PDF 114: "[M]^{(0,1)}_{R₁' r₁}" (no prime on r₁) kept as seen.
- PDF 113: (23) is first stated with ∂/∂x, ∂/∂y (not x₁, y₁), as printed; again on PDF 115.
- PDF 104 fn: the three formulas the footnote sets as displays are inline `<m>\displaystyle …</m>`, because a
  PreTeXt `fn` cannot hold an `md` (validation refuses it).
- Italic passages (theorem-like statements set in running text, e.g. the problem of reduction on PDF 95, the
  claims at the ends of §§ 9, 21) are `<em>`; mathematics inside them is not emphasised.
- PDF 106 "(D = …)": the functional determinant is printed D, the same letter as the coefficient D; kept.
- v/ν: only v occurs (functions v, v', v₁ …), all variables; no ν.
- "Ann. Sc. de l'Ecole Normale Sup." (PDF 135) is printed in quotation marks: `<q><pubtitle>…</pubtitle></q>`.

## Conventions to add

- ϰ (curly kappa, PDF 113–115) is written `\varkappa`.
- Equation labels with "bis" are `\tag{$9^{\text{bis}}$}`; references to them are `xref` with custom text
  `(<m>9^{\text{bis}}</m>)`.
- Printed contour symbols Γ with subscripts (Bernstein's Γ_{OAa}) are `\Gamma_{...}`.
