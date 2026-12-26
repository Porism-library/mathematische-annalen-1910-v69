# Manifest: faber-1910

Georg Faber, *Über stetige Funktionen. (Zweite Abhandlung.)*, Math. Ann. 69, printed pp. 372-443 (PDF 376-447; offset 4).

## 1. Front matter

- Title "Über stetige Funktionen." with subtitle "(Zweite Abhandlung.)", PDF 376; kept together as the chapter title.
- Byline "Von Georg Faber in Stuttgart." (small capitals), PDF 376: `<author>Georg Faber</author>`, byline kept in a comment.
- No date, abstract, keywords. "Inhaltsverzeichnis" with page numbers ("Seite"), PDF 376.

## 2. Divisions

| printed | PreTeXt | xml:id | page (PDF) |
|---|---|---|---|
| Inhaltsverzeichnis | introduction (first part) | faber-1910-inhaltsverzeichnis | 372 (376) |
| Einleitung | introduction (titled `paragraphs`) | faber-1910-einleitung | 373 (377) |
| I. Abschnitt. Stetigkeit, Differenzierbarkeit, Rektifizierbarkeit. | section 1 | faber-1910-abschnitt-1 | 377 (381) |
| § 1. Bedingung für die Nichtdifferenzierbarkeit stetiger Funktionen | subsection (shown "§ 1") | faber-1910-art-1 | 377 (381) |
| § 2. Über die Tangenten rektifizierbarer Kurven | subsection | faber-1910-art-2 | 381 (385) |
| § 3. Fortsetzung des Nachweises, daß rektifizierbare Kurven Tangenten besitzen | subsection | faber-1910-art-3 | 389 (393) |
| § 4. Konstruktion monotoner Funktionen. Mengentheoretisches | subsection | faber-1910-art-4 | 395 (399) |
| II. Abschnitt. Fouriersche Reihen. | section 2 | faber-1910-abschnitt-2 | 401 (405) |
| § 5. Konvergenz Fourierscher Reihen | subsection | faber-1910-art-5 | 401 (405) |
| § 6. Stetige Funktionen mit divergenten und ungleichmäßig konvergenten Fourierschen Reihen | subsection | faber-1910-art-6 | 409 (413) |
| III. Abschnitt. Trigonometrische Interpolation. | section 3 | faber-1910-abschnitt-3 | 417 (421) |
| § 7. Konvergenzuntersuchung | subsection | faber-1910-art-7 | 417 (421) |
| § 8. Stetige Funktionen, bei denen die trigonometrischen Interpolationsformeln divergieren oder ungleichmäßig konvergieren | subsection | faber-1910-art-8 | 424 (428) |
| § 9. Beziehungen zwischen Fourierscher Reihe und trigonometrischer Interpolation | subsection | faber-1910-art-9 | 431 (435) |
| § 10. Verhalten der trigonometrischen Interpolationsformeln an Unstetigkeitsstellen | subsection | faber-1910-art-10 | 439 (443) |

The Abschnitte are printed with Roman numerals I-III; PreTeXt numbers the sections 1-3 (same numbers, Arabic). The §§ run 1-10 straight through; the house stylesheet shows a subsection whose id ends in `-art-N` as "§ N".

## 3. Numbered items

- Equations (1)-(190), one run through the article, numbered at the left margin: `md number="yes"` (or `mrow number="yes"`), xml:id `faber-1910-eq-N`. Any variant label (primes, letters) by hand with `\tag{}`. The full list is checked in pass 3 against the file (see notes).
- Equations as written: (1)-(51) numbered by PreTeXt in run; from the repeated (51) on PDF 397 every label by hand with `\tag{}` (primed and lettered labels by hand throughout). Labels never printed: (52), (65), (90), (171). Labels printed twice: (27), (51), (62), (70).
- Theorem-like statements (all unnumbered in the original; PreTeXt numbers them): 21 `theorem` (italic statements the text calls "Satz" or sets as results: satz-zuwachs, satz-mass-null, satz-38, satz-39, satz-sehne-intervalle, satz-sehne-bogen, satz-tangente, satz-nullen-einsen, satz-menge-kleiner, satz-menge-groesser, satz-menge-m, satz-84, satz-lipschitz-dini, satz-lipschitz-dini-intervall, satz-dirichlet-jordan, satz-144, satz-rektifizierbar-interpolation, satz-jordan-interpolation, satz-fourier-konv-interpolation-div, satz-interpolation-konv-fourier-div, satz-schluss) and 3 `lemma` (the letter-spaced run-in "Hilfssatz:"/"Hilfsatz:" on PDF 420, 422, 424: hilfssatz-119, hilfssatz-128, hilfssatz-logdelta).
- Footnotes: 36 (faber-1910-fn-1 … fn-36).
- Figures: Fig. 1 (PDF 399), Fig. 2 (PDF 444), Fig. 3 (PDF 445): `faber-1910-figure-1..3`.
- Footnotes: marks *), **), ***), †) restart on each page; `faber-1910-fn-N` in order.

## 4. Numbering scheme

Article numbering (`porism.numbering="article"`): equations (1), (2), ... as printed; figures 1-3 on the distinct figure counter.

## 5. Macros and notation

- δ_ν (heights of the triangles), \overline{\delta}_n (largest |δ_n|), \underline{\delta}_n (smallest): written with `\overline`, `\underline`; no new macro.
- J_N(f(x)) trigonometric interpolation. ≦, ≧ as `\leqq`, `\geqq` (conventions).
- Σ printed with its index letter beside the sign and the limits above and below: written `\sum_{\nu=1}^{\infty}` (judgment, see notes).

## 6. Bibliography

None: references are in footnotes, kept there with `pubtitle` for journal and book titles.

## 7. Figures

Three figures, cropped from the scan (`./scan crop`), not redrawn.

## 8. Render risks

Over- and underlined δ; `\leqq`/`\geqq`; nothing font-dependent beyond these.

## 9-11. Unreadable, apparent errors, judgments

Kept in `notes.md`, each with its PDF page.
