# Manifest: landsberg-1910

Georg Landsberg, "Theorie der Elementarteiler linearer Integralgleichungen."
Printed pages 227-265, PDF pages 231-269. Language German.

## 1. Front matter

- Title (PDF 231): "Theorie der Elementarteiler linearer Integralgleichungen."
- Byline: "Von Georg Landsberg in Kiel." (name in small capitals) -> `<author>Georg Landsberg</author>`.
- Inhaltsverzeichnis (PDF 231) with page numbers ("Seite"): Einleitung 227, § 1 229, § 2 231,
  § 3 232, § 4 236, § 5 238, § 6 246, § 7 258, § 8 261.
- Signed at the end (PDF 269): "Kiel, August 1909."
- No abstract, keywords, date of receipt.

## 2. Divisions

| printed | title | id |
|---|---|---|
| Inhaltsverzeichnis + Einleitung (unnumbered) | | `landsberg-1910-intro` (introduction), Einleitung paragraph `landsberg-1910-einleitung` |
| § 1 | Reziproke Funktionensysteme | `landsberg-1910-sec-1` |
| § 2 | Das Multiplikationstheorem für Integraldeterminanten | `landsberg-1910-sec-2` |
| § 3 | Die Fredholmsche Funktion und die adjungierten Formen eines Kernes | `landsberg-1910-sec-3` |
| § 4 | Lineare Integralgleichungen | `landsberg-1910-sec-4` |
| § 5 | Lösung der linearen Integralkongruenz und Bestimmung der Eigenfunktionen im Falle eines einfachen Elementarteilers | `landsberg-1910-sec-5` |
| § 6 | Lösung der Integralkongruenzen für den Fall mehrerer Elementarteiler | `landsberg-1910-sec-6` |
| § 7 | Reduktion der Kernfunktion | `landsberg-1910-sec-7` |
| § 8 | Kernkörper | `landsberg-1910-sec-8` |

The §§ are sections numbered 1-8, as PreTeXt numbers them: no renumbering.

## 3. Numbered items

Equation numbers are printed at the left margin and restart in each §: every label is
hand-written with `\tag{...}` (rule for articles that restart numbering per section).
Identifiers `landsberg-1910-sN-eq-LABEL` (primes as `p`, letters kept: `s3-eq-11a`).
Labels as found (confirmed on the zooms in pass 2; final list in notes):

- § 1: (1), (2).
- § 2: none (the multiplication theorem display is unlabelled).
- § 3: (1)/(a)?, (2), (3), (3'), (4), (4'), (5), (6), (7), (7'), (8), (8'), (9), (10), (11a), (11b).
- § 4: (1)-(9), (8a).
- § 5: (1)-(10).
- § 6: (1)-(28) with (10a), (10b), (17a), (17b) and similar.
- § 7: none.
- § 8: (1)-(7) or so.

Blocks: the italic statements (§ 5 "Satz" p. 242, § 6 Hauptresultat p. 253, § 6 Satz p. 256 etc.,
§ 7 "Theorem:") are `theorem` blocks; the run-in "Theorem:" of § 7 keeps no title (the word is the
block name).

## 4. Numbering

`porism.numbering="article"`; displays hand-tagged throughout.

## 5. Macros and notation

Kernels K(s,t), Fredholm function F(z), adjoint forms F(z; x / y) written as
`F\left(z, \begin{smallmatrix} x \\ y \end{smallmatrix}\right)` style two-row arguments;
use `\binom`-like stacked arguments with `\genfrac{}{}{0pt}{}{x}{y}`. Congruences
`(\text{mod. } (z-\lambda)^p)`. Fraktur none. ≦ written `\leqq` per conventions.

## 6. Bibliography

Footnote citations only (Fredholm, Hilbert, Schmidt, Landsberg Crelle 116, Kneser, Hadamard,
Kowalewski, Fischer, Wirtinger, Schur); kept in `fn` with `pubtitle` for journals/books.

## 7. Figures

One unnumbered figure, PDF 248 (printed 244): the bordered square system for p = 4 with
diagonal lines ("die nebenstehende Figur"). Cropped as `landsberg-1910-figure-1`.

## 8. Render risks

Stacked two-row arguments of the adjoint forms; large determinants (arrays).

## 9. Unreadable

PDF 269: one broken subscript, supplied (see notes.md).

## 10. What looks wrong

Listed with PDF pages in notes.md ("Looks wrong in the original").

## 11. Judgments

See notes.md.
