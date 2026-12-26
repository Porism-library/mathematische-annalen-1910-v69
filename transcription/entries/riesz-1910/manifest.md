# Manifest: riesz-1910

F. Riesz, *Untersuchungen über Systeme integrierbarer Funktionen.*, Mathematische Annalen 69,
printed pages 449–497 (PDF 453–501). The entry has its pages to itself: it starts at the top of
PDF 453 and ends on PDF 501, followed by a rule and blank space (Holmgren starts on PDF 502).

## 1. Front matter

- Title (PDF 453): "Untersuchungen über Systeme integrierbarer Funktionen."
- Byline: "Von Friedrich Riesz in Budapest." (name in small capitals) → `<author>Friedrich Riesz</author>`, the full byline in a comment.
- Printed table of contents "Inhaltsverzeichnis." (Einleitung, §§ 1–16, with page numbers under "Seite") → a `ul` in the chapter's `introduction`, each line an `xref` to its section.
- No date, abstract, keywords, or acknowledgements.

## 2. Divisions

| printed | element | xml:id |
|---|---|---|
| Inhaltsverzeichnis | `introduction` (heading as a `p`) | `riesz-1910-inhalt` |
| Einleitung (unnumbered) | paragraph in the introduction | `riesz-1910-einleitung` |
| § 1. Das Lebesguesche Integral | section 1 | `riesz-1910-sec-1` |
| § 2. Ungleichungen und Konvergenzsätze | section 2 | `riesz-1910-sec-2` |
| § 3. Die Funktionenklasse [L^p] | section 3 | `riesz-1910-sec-3` |
| § 4. Satz über die Annäherung … | section 4 | `riesz-1910-sec-4` |
| § 5. Das unbestimmte Integral … | section 5 | `riesz-1910-sec-5` |
| § 6. Starke und schwache Konvergenz … | section 6 | `riesz-1910-sec-6` |
| § 7. Hauptsatz über schwache Konvergenz | section 7 | `riesz-1910-sec-7` |
| § 8. Bedingung für die Lösbarkeit … Die Bedingung ist notwendig | section 8 | `riesz-1910-sec-8` |
| § 9. Die Bedingung ist hinreichend: Endlich viele Gleichungen | section 9 | `riesz-1910-sec-9` |
| § 10. … Abzählbar unendlich viele Gleichungen | section 10 | `riesz-1910-sec-10` |
| § 11. Mehr als abzählbar unendlich viele Gleichungen … | section 11 | `riesz-1910-sec-11` |
| § 12. Die lineare Funktionaltransformation | section 12 | `riesz-1910-sec-12` |
| § 13. Umkehrung der linearen Funktionaltransformation | section 13 | `riesz-1910-sec-13` |
| § 14. Die Funktionalgleichung ξ(x) − λK[ξ(x)] = f(x). Der symmetrische Fall | section 14 | `riesz-1910-sec-14` |
| § 15. Fortsetzung: Der Volterrasche Typus | section 15 | `riesz-1910-sec-15` |
| § 16. Übertragung der Resultate … Ein Übertragungsprinzip | section 16 | `riesz-1910-sec-16` |

No division is renumbered: §§ 1–16 are sections 1–16.

## 3. Numbered and unnumbered items

Equations: printed (1)–(32) in one run, at the left margin → `number="yes"`, ids `riesz-1910-eq-N`.
From PDF 482 the printed labels run (35), (34), (35), (36), …, (52): all of these are hand-labelled
with `\tag{}` (ids `riesz-1910-eq-35a`, `-eq-34`, `-eq-35b`, `-eq-36` … `-eq-52`). The Volterra
equation on PDF 498 is unlabelled but cited as "(53)" on PDF 499: id `riesz-1910-eq-53`, no label.

Theorem-like blocks (all unnumbered on the page, statements in italics):

| page | what | element | xml:id |
|---|---|---|---|
| 458 | Satz (majorant) | theorem | `riesz-1910-satz-majorante` |
| 461 | Satz (products) | theorem | `riesz-1910-satz-produkt` |
| 463–464 | Satz (approximation) | theorem | `riesz-1910-satz-annaeherung` |
| 466 | Satz (indefinite integral) | theorem | `riesz-1910-satz-integral` |
| 469 | definition of weak convergence | definition | `riesz-1910-def-schwach` |
| 470–471 | Hauptsatz | theorem | `riesz-1910-hauptsatz` |
| 478 | Satz (solvability) | theorem | `riesz-1910-satz-loesbarkeit` |
| 479 | Satz (representation of A_f) | theorem | `riesz-1910-satz-darstellung` |
| 482 | "Die Vorschrift … definiert somit …" | theorem | `riesz-1910-satz-transponierte` |
| 483–484 | criterion for (34) | theorem | `riesz-1910-satz-funktionalgleichung` |
| 486 | inverse transformation | theorem | `riesz-1910-satz-umkehrung` |
| 487 | |λ| < 1/M_K | theorem | `riesz-1910-satz-neumann` |
| 488 | real symmetric case | theorem | `riesz-1910-satz-singulaer` |
| 492 | maximum | theorem | `riesz-1910-satz-maximum` |
| 496 | Satz I. (with "Beweis.") | theorem, title I, proof | `riesz-1910-satz-I` |
| 497 | Satz II. | theorem, title II | `riesz-1910-satz-II` |
| 497–498 | Satz III. | theorem, title III | `riesz-1910-satz-III` |
| 501 | Übertragungsprinzip | principle | `riesz-1910-uebertragungsprinzip` |

Footnotes: 45 (`riesz-1910-fn-1` … `-fn-45`), marked *), **), ***), †) on each page.

## 4. Numbering

Journal volume, `porism.numbering="article"`: the build numbers equations (1)–(32) as printed;
everything after is hand-labelled.

## 5. Notation

- Fraktur 𝔐 → `\mathfrak{M}`; italic M where printed (PDF 458, 467).
- Fraktur 𝔗 (transposed transformation) → `\mathfrak{T}`; Fraktur 𝔎 → `\mathfrak{K}`; barred 𝔎̄ → `\bar{\mathfrak{K}}`.
- ≦/≧ → `\leqq`/`\geqq` (conventions).
- overlined "sign" → `\overline{\operatorname{sign}}`; plain sign → `\operatorname{sign}`.
- overlined lim (upper limit) → `\varlimsup`.
- [L^{p/(p-1)}] → `\Bigl[L^{\frac{p}{p-1}}\Bigr]`.
- stacked "1/0 für x ≦/> ξ" → `\genfrac{}{}{0pt}{}{…}{…}`.
- No macros added.

## 6. Bibliography

None as a list; all references are in footnotes, transcribed as printed with `pubtitle`.

## 7. Figures and tables

None.

## 8. Render risks

`\varlimsup`, `\genfrac`, `\mathfrak` — all standard in MathJax and amsmath.

## 9. Unreadable

Nothing unreadable. A reader's pencil marks on PDF 467, 471, 478, 482, 484 cover a few glyphs; each read from what remains (see notes).

## 10–11. What looks wrong; judgments

See notes.md.
