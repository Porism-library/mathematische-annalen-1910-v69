# Notes: landsberg-1910

Georg Landsberg, "Theorie der Elementarteiler linearer Integralgleichungen.", printed pp. 227-265,
PDF 231-269. File: `source/entries/landsberg-1910.ptx`.

## What was done

- Pass 1: manifest (`manifest.md`) from the OCR of all 39 pages and a look at each page image.
- Pass 2: the whole entry, page by page, from the heading on PDF 231 to "Kiel, August 1909." on
  PDF 269 (the next entry, koch-1910, begins on PDF 270). Prose from the OCR checked against the
  page images; every display read from 300-dpi zooms (600 dpi where a sign or index was in doubt).
  A page comment `<!-- page N (PDF M) -->` marks every printed page.
- Pass 3: `./scan validate` is clean; every reference has its target.

## Structure

- Byline: `<author>Georg Landsberg</author>`; printed "Von Georg Landsberg in Kiel." (comment).
- Inhaltsverzeichnis and Einleitung in the chapter's `introduction` (as hellinger-1910 does),
  the contents as a list of `xref`s with the printed page numbers.
- §§ 1-8 are `section`s; PreTeXt's numbers 1-8 are the printed ones. **Renumbered divisions: none.**
- Statements set in italics and marked up as `theorem` (no heading printed except § 7's "Theorem:"):
  multiplication theorem (§ 2, PDF 235), product theorem (§ 5, PDF 246), form of the solutions of the
  first congruence (§ 6, PDF 253), Hauptresultat (§ 6, PDF 257-258), linear independence (§ 6, PDF 260),
  reduction theorem (§ 7, PDF 262).
- Judgment: italic assertions embedded in a sentence or a numbered list item were kept as `em` in the
  paragraph, not made blocks: § 5 "jede der beiden Kongruenzen ... eine einzige primitive Lösung
  besitzt" (PDF 242-243), § 5 "die beiden Funktionensysteme ... reziproke Systeme" and "Es sind also
  die Funktionen ... reziprok" (PDF 247, 249), § 6 statement on the second congruence (15)-(16) (PDF 254,
  inside "und hieraus ergibt sich, daß ..."), § 6 "der Modul ... enthalten ist" (PDF 255), § 6 III.
  (PDF 260), § 6 IV. orthogonality (PDF 261). A reviewer may prefer `theorem` for § 6 III and for (15)-(16).
- One unnumbered, uncaptioned figure (PDF 248), cropped as `assets/landsberg-1910-figure-1` (box
  68, 208, 98, 102 pt); `figure` with empty caption and a description. The crop's edges were not
  inspected visually: please check them.

## Numbering

Equation numbers restart in each §, so every label is hand-written with `\tag{...}`:
§ 1 (1), (2); § 3 (1)-(10), (3a), (6a), (7a), (8a), (11¹), (11²); § 4 (1)-(9), (8a); § 5 (1)-(10);
§ 6 (1)-(28) with (10a), (10b), (17a), (17b) ((10a), (21), (10b), (22) sit inside the Hauptresultat,
after (20), as on the page); § 8 (1)-(8).
§§ 2 and 7 have no numbered displays. Ids `landsberg-1910-sN-eq-LABEL`.
(11¹), (11²) are written `\tag{$11^1$}`, `\tag{$11^2$}`, as the page prints superscripts.

Page references ("S. 235", "S. 239", "S. 243", "S. 252", "S. 262") are `xref`s with the printed words,
to: § 3 (10) (PDF 239); § 5 (3) (PDF 243); the § 5 paragraph on linear independence
(`landsberg-1910-s5-unabhaengig`, PDF 246-247); the § 6 paragraph on the Kronecker reduction
(`landsberg-1910-s6-kronecker`, PDF 255-256); the § 8 paragraph generalizing the eigenfunctions
(`landsberg-1910-s8-allgemein`, PDF 266).

## Notation choices (Conventions to add)

- The adjoint integral forms F(z; x / y) print their function arguments in two rows inside the
  parentheses. New macro in `main.ptx`: `\stk{top}{bottom}` = `\genfrac{}{}{0pt}{1}{#1}{#2}`.
- The resolvent ("lösende Funktion") is printed with a sans-serif K, distinct from the kernel's italic K:
  written `\mathsf{K}(z, s, t)` (PDF 241-242 onward).
- The index printed as a Greek kappa in § 6 (x^{(ϰ)}, p_ϰ, PDF 251-252) and in the determinant elements
  on PDF 245 (ϰ_{11} ...) is written `\varkappa`, which is the printed open form.
- ϱ is written `\varrho` (the printed form throughout).
- "mod." congruences as `(\text{mod. } (z - \lambda)^p)`, with or without the full stop as printed.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 236: in the general term, last factor `\varphi_\nu(x_n)` where `\psi_\nu(x_n)` is meant.
- PDF 237 (3a): the sum's upper limit is n (not ∞).
- PDF 239 (9): `f(\zeta)` without the index n.
- PDF 244 (5): left side `\varphi_z(z)` for `\varphi_z(s)`.
- PDF 245: determinant elements printed with ϰ where § 3 has k.
- PDF 251 (4): a comma after t before the bar, absent in (3).
- PDF 253 (11): lower row y^{(1)}, ..., y^{(r)} where v^{(1)}, ..., v^{(r)} is meant.
- PDF 254, 255: `F_{gh}` where (18) defines F_{ϱσ}.
- PDF 257: second line `... + A_r \psi_z^{(r)}(t)` (A for B); (20) second line `\psi_z(t)\, dt`.
- PDF 258: "Fundamentallösungen (19)" where (21) is meant.
- PDF 259 (24): second line `\psi_{e_\varrho-1}^{(\varrho)}(s)` with argument s; text after (27):
  `\varphi_0^{(\varrho)}(t)` where ψ is meant.
- PDF 260-261: no bar before the stacked arguments of K(z, s, t, ...) (contrast (3), (4) of § 6).
- PDF 261: `N F'_{\varrho\varrho}(\sigma)` (σ for z).
- PDF 264: range "(α = 0, 1, ⋯, e_ϱ = 1)" with an equals sign.
- PDF 264: "Fredholmsche Funktion des Kerne K(s, t)"; "die Restfunktion L(s, t)" (M meant). Kept.
- PDF 267 (7): `\frac{3 c_3}{\lambda^2}` in the second line.
- PDF 268: "einer linearen Transformationen". Kept.

## Unreadable / supplied

- PDF 269: subscript of φ̄ on the right side of the second equation of the final system is a blot;
  supplied as 0 (the system forces it), with an `UNREADABLE` comment.

## For the reviewer to check

- PDF 244: "Bestimmung der Eigenfunktion φ_h(s), resp. ψ_h(t)" — the tiny subscript read as h
  (same glyph as ψ_h(t) on PDF 247); at 600 dpi it might be λ.
- PDF 235 multiplication theorem: the 1/n! factor and the layout of the two n×n determinants were read
  from the zoom; please compare.
- PDF 231 footnote: Fredholm's Öfversigt pages read "S. 39-46" and Acta "Bd. 27 (1903), S. 365-390";
  Hadamard "(1893)" (PDF 237); Schmidt "Bd. 63, S. 433-476" (PDF 232); Crelle "S. 331-349" (PDF 232).
  The OCR garbles these numbers; they were read on zooms.
- Footnote marks printed inside displays (PDF 242, 251, 252, 253) are hung just after the display.
- ≠ printed like + (PDF 242 F(λ, x/y) ≠ 0; PDF 255 N ≠ 0; PDF 265 μ ≠ λ): written \neq, by the
  conventions' rule.

## References outside the entry

None to other entries of the book (all citations are to outside works, kept in footnotes with
`pubtitle` for journals and books).
