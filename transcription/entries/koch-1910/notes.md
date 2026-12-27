# Notes: koch-1910, "Sur un théorème de M. Hilbert." (Helge von Koch)

Printed pages 266–283, PDF 270–287. The whole entry is transcribed in
`source/entries/koch-1910.ptx`, from the heading to the closing "Djursholm, 24 août 1909."
`./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 270 287`) and wrote the manifest.
- Pass 2: took the prose from the OCR and checked it against zooms of the page. Read every formula
  from zooms (270–300 dpi; 450–900 dpi for dense or doubtful spots). Put page comments at each
  printed page, an `Original` comment before each numbered display, division and footnote, and
  an `xref` for every equation reference.
- Pass 3: `./scan validate` clean. Checked the display count page by page against the scan.

## Structure

- The opening text is an `introduction`. Articles 1.–5. are `section`s with empty titles
  (ids `koch-1910-art-1` … `-art-5`), so PreTeXt prints the bare numbers 1–5, as the page does.
  No renumbered divisions.
- Equations: unprimed (1)–(57) have `number="yes"` (they run with no gap). Primed labels are
  hand tags: (2'), (9'), (13'), (17'), (37'), (37''), (41'), (48'), (53'), (55'). The survey
  said (1)–(58); the article's last number is (57).
- (21), (22), (23) are three numbered lines of one `md` (PDF 275). The two unnumbered lines after
  "d'où" and (24) are one `md`, with (24) on its last row.
- The italic summary on PDF 286 ("Soit donnée une forme quadratique réelle quelconque …") has no
  heading. Following the standing rule it is a `theorem` (koch-1910-theorem-resume), so PreTeXt
  adds a heading that the original does not print.
- **Footnotes with displays.** Footnote **) on PDF 279 has five displayed formulas and footnote *)
  on PDF 284 has four. PreTeXt's `fn` cannot hold a display, so they are inline `<m>` there,
  with a comment in each footnote. A reviewer should check this; it goes against the "display
  is `md`" rule because the schema forces it.
- Byline "Par Helge von Koch à Stockholm." is an `<author>` element, with the printed form in a comment.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 271: "demontrés" without the first accent.
- PDF 272: "égal a n'" (no grave accent); "de dégre ≧ 2" (for "degré").
- PDF 272: "d'apres lesquelles" without accent (elsewhere "d'après").
- PDF 273, (18): the denominator of the first fraction is printed "D(λ)", where Δ(λ) is meant.
- PDF 276: "comparé a (27)" without accent. PDF 283: "supérieurs a tout" without accent.
- PDF 278: in E_2 = lim(…), the last term's superscript prints "(ν)" for (n) (600 and 900 dpi zooms).
- PDF 280, (40): "λ f_n(x)" where f(x) seems to be meant (600 dpi zoom).
- PDF 281, last formula: in the denominator the superscript is "ν_1 − 1" without brackets, and no
  subscript 1 is visible. Similarly PDF 282, R^{(2)}: the denominator superscript is "ν_1 − 2"
  without brackets (with subscript 1). Both kept as printed.
- PDF 282, (47): the first square root has Σ with no index k, the second has Σ_k. Kept.
- PDF 283, (48'): the page shows no subscript p on L^* (there is a gap where it would stand). Kept
  as "[L^*(x)]^2", with a comment.
- PDF 283: in "x'^2/λ_1^* + x'^2/λ_2^* + ⋯" the numerators show no subscripts. Kept.
- PDF 283, (49): the first sum has k beneath it and the summand a_{ii}. Kept.
- PDF 285: "les formules (52), (52') ont lieu", where (53), (53') seem to be meant; there is no
  (52'). (52) is linked; "(52')" is plain text with a comment.
- PDF 286: "fonction entière (53)" and "du déterminant (53)", where (54) seems to be meant. Linked
  to (53) as printed, with comments.
- PDF 284: "et arrive ainsi" (no subject). It reads that way and is kept without comment.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 270, (4): a raised dot after Σ a_{ik}^2 (the sentence goes on), left out as a stray mark.
- PDF 273: a stray raised dot after "qu'on a" before (19). PDF 279: a stray dot after "d'après (25):".
- PDF 283, (48'): the subscript of a is broken; read a_{ik}.
- PDF 284, footnote: a stray stroke left of "a²_{ik} x_i² x_k² t_i² t_k²".

## Judgments for a reviewer

- Fraktur 𝔓_p (PDF 277) is written `\mathfrak{P}_p`.
- Rho is `\varrho` throughout (L_{ϱp}, E_ϱ^{(n)}, ϱ = ν_1 − 1). The 600 dpi zoom on PDF 272 shows
  the curled form.
- The second index in "L_{pq}(x)" (PDF 282) and in "E_{pq}" (PDF 285, 286) is read as Latin q.
  The glyph has a straight descender, unlike the curled ϱ, and the theorem writes
  "(p, q = 1, 2, ⋯)". Check PDF 282, line "rangeons les formes L_{pq}(x)".
- ν is used for the multiplicities and indices (ν_1, ν_p, δ_{μν}, λ_ν^{(n)}), following the conventions.
- The crossed sign that looks like + is `\neq` at "i ≠ j" (2'), "i ≠ k" (PDF 271 and the
  footnote on 279), and "p ≠ q" (37''). In each case only a relation makes sense.
- German quotation marks »beschränkt« »vollstetig« (PDF 270) are `<q>`.
- In the footnotes, only journal and collection titles are `<pubtitle>` (Nachr. … Göttingen;
  Bihang …; Rendiconti …; Monatsberichte …; Mathem. Werke). Paper titles are plain text.
- The minor symbols (i_1 ⋯ i_r / k_1 ⋯ k_r) are `pmatrix`, with columns where the page aligns
  the indices.

## Conventions to add

- Determinant-minor symbols with two rows of indices in parentheses: `pmatrix` (not `\binom`).
- A footnote holding displayed formulas: set them inline in the `fn`, with a comment.

## Renumbered divisions

None.

## Second pass (after the word-coverage check, 84% against 85%)

- Compared the OCR text of the low pages (PDF 271, 273, 274, 275, 277, 278, 279, 280, 286) line by
  line with the transcription. I found no missing prose. What the transcription lacks is the
  running heads, page numbers and margin equation labels (left out on purpose) and the OCR's
  garbled readings of the formulas and accents ("&tant", "done", "Ay", "Dad").
  PDF 274: zoomed in to check "si l'un au moins des indices": the page has "l'un" (the OCR
  dropped the "l'").
- PDF 279: the page comment had split "multi-plions" in two. It now follows the whole word, with a
  comment saying that the page begins inside it.
- PDF 284, footnote: in "Σ |a_ii| c_i² = quantité finie" the words are now prose after the formula,
  no longer `\text{}` inside it.
- I tried typographic apostrophes (’, as printed) and reverted them, because PreTeXt's validator
  flags U+2019 and asks for U+0027. Apostrophes are straight, as in the rest of the book.
