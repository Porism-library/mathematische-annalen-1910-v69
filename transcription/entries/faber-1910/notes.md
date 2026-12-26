# Notes: faber-1910

Georg Faber, *Über stetige Funktionen. (Zweite Abhandlung.)*, Math. Ann. 69, printed pp. 372-443, PDF 376-447. The entry starts at the title on PDF 376 (the top of that page is blank, with show-through) and ends with the closing rule on PDF 447; the next entry (klein-1910) begins on PDF 448.

## What was done

- Pass 1: manifest (`manifest.md`) from the contents list, the survey and a first reading.
- Pass 2: every page read in two 300-dpi zooms (upper and lower half), with further zooms at 600-1200 dpi for small exponents, labels and doubtful signs; prose checked against the OCR text layer, mathematics read from the images. Three figures cropped (`./scan crop`), not redrawn.
- Pass 3: `./scan validate` is clean ("validation: clean"; "references: every one has its target"). No HTML/PDF build was made (left to the worker and reviewer).
- No macros were added to `source/main.ptx`.

## Structure

- Contents list ("Inhaltsverzeichnis") and "Einleitung" are in the chapter's `introduction`; both headings are paragraphs of their own (an introduction admits no titled `paragraphs`, and making the Einleitung a section would renumber the Abschnitte). Einleitung heading id: `faber-1910-einleitung`.
- I.-III. Abschnitt = sections `faber-1910-abschnitt-1..3`; §§ 1-10 (numbered straight through) = subsections `faber-1910-art-1..10`.
- § 7 heading prints "Konvergenzuntersuchungen", the contents list "Konvergenzuntersuchung": each kept as printed in its place.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. Abschnitt | section 1 | faber-1910-abschnitt-1 |
| II. (Zweiter) Abschnitt | section 2 | faber-1910-abschnitt-2 |
| III. (Dritter) Abschnitt | section 3 | faber-1910-abschnitt-3 |
| § 1 - § 4 | subsections 1.1-1.4 (shown "§ n" where the house stylesheet's printed-number option is on) | faber-1910-art-1 … art-4 |
| § 5, § 6 | subsections 2.1, 2.2 | faber-1910-art-5, art-6 |
| § 7 - § 10 | subsections 3.1-3.4 | faber-1910-art-7 … art-10 |

All references to §§ inside the entry are `xref`s with the printed text ("§ 7", "§§ 5, 6").

## Equation numbering (reviewer, please check the approach)

- (1)-(51) are `number="yes"` (one run). On PDF 397 the page prints **(51) a second time and has no (52)**, so the counter can no longer match: from there on **every label is written by hand** with `\tag{}`, and references to them are `xref text="custom"`.
- Labels printed twice: (27) (PDF 386 and 391), (51) (PDF 392, 397), (62) (both on PDF 400), (70) (PDF 402, 405). Each occurrence is tagged as printed; ids `…-eq-62-second`, `…-eq-70-second`, `…-eq-51-second`.
- Labels never printed: (52), (65), (90), (171). The text cites "Differenz (65)" on PDF 400 (the difference is (64); linked to (64), comment), and cites "(132')" on PDF 424 for a display that carries no label (id on its first `mrow`, `faber-1910-eq-132p`). "(157')" in a footnote on PDF 431 has no counterpart (left as text).
- Multi-line displays with one label: `\begin{aligned}…\end{aligned}\tag{n}`; the label's vertical position (first line / centred) is a typographic difference.

## Readings settled from the mathematics (please glance at these)

- **Tiny exponents 2^{ν²}, 2^{n²}** (Einleitung example PDF 379; PDF 403 footnote; § 6 PDF 414-421): unreadable on their own at any zoom. Read as squares because PDF 417-418 decides it: the bound (113) is exactly 1/2^{2n} for M = 2^{n²}, and the text says "von der Größenordnung n²".
- **Exponent M³** in (151b), (151c), (169) and 2^{3ν²} in (177), (178): confirmed by (1 − π²/4M²)^{M³} ~ e^{−π²M/4} on PDF 437.
- **π³/2** in (93''), (93''') (PDF 411-412): exponent too small to be sure (2 or 3); read 3, not decidable from the mathematics (either bound is valid). A small mark over the subscript of k_n in the last line of (93'') read as a blemish, since (93''') has (k_n + k)².
- **ξ (not ζ)** for ξ_{n_ν} in (178)-(180) (PDF 439-440), by the glyph's three-tier shape.
- **"+" read as ≠** (conventions: decide from the mathematics): PDF 423 (l ≠ i), 429 (x ≠ π/M), 431 (lim ≠ 0), 432 (x' ≠ π), 444 (0 ≠ f(x'); f(x'+0) ≠ f(x'−0)).
- **ν vs v**: all are indices, written ν (conventions).
- **lim with both bars** (PDF 403 twice, 404): printed with a bar above and below; it means "either limit of indetermination" (the text: "die eine Unbestimmtheitsgrenze"). Written `\mathop{\overline{\underline{\lim}}}`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 383: "dyadrisch"; "Setzt man dagegen statt (1) voraus" ((7) meant; linked to (1)).
- PDF 385: "x = f(2/2ⁿ)" for "y = f(2/2ⁿ)".
- PDF 386: "ein Zahl x'". PDF 387: "eine Häufungsstellen", "bezeichnet merden".
- PDF 388: "|s_n(x') − s(x)|" (subscript missing).
- PDF 390: second derivative printed without "=" and without bar under its lim; in the double sum the limits 2ⁿ−1 / ∞ stand the other way round from (15).
- PDF 392: "der Bedingung (8) genügt" ((11) meant).
- PDF 394: "lim Δx/ds" (ds for Δs).
- PDF 398: "Ich teile die y in zwei Klassen". PDF 399: "Gesamtlange".
- PDF 400: "sein Außerdem" (no stop); factor "2^N" (2^{−N} needed for the following equality).
- PDF 401: "Differentalquotient"; "aus dem Entwickelungen".
- PDF 408: "[R_n(x + 2t) + R_n(x − 2t] dt" (parenthesis missing).
- PDF 409: "lim_{h=∞}" (twice) and "f(h)" for f(ξ) in (88), (89). PDF 410: "f(x) + h)".
- PDF 413: "im 65. Annalenband" (the paper cited elsewhere for the Maßfunktion is Bd. 66; kept).
- PDF 416 (109) and PDF 418: an absolute-value bar missing ("+ t_N(φ(x))|", "T_N(φ(x))| + 1"); PDF 418 "N = 2n²" (n on the line; 2^{n²} meant).
- PDF 422: (126) ends "b_{qM+1}"; (128) second term "|b_{N+2}|"; "Hilfsatz" spelling. PDF 423: (130) second line, a parenthesis closed only by the bracket.
- PDF 425: "Größenodnung"; "(138), 139)". PDF 427: "f 2(l+1)π/M" without parentheses; "i = k + 3".
- PDF 430: "N_ν (0 = 1, 2, …)". PDF 431: "Lipschitzschen Bedingung (43)" (linked to (43) as printed).
- PDF 434: "(x = 1, 2, …)" for ν. PDF 435: "Unsersuchung". PDF 436: "kanu"; (169) second line "0 ≧ x ≧ 4kπ/M" without minus.
- PDF 437: "|f_M(x − 2)t|". PDF 439: (178) has ω where χ is expected (twice). PDF 440: (180) last sum lower limit "k = 1" (k + 1 meant).
- PDF 442: "uud zwar darf bei dem Kombinationen". PDF 445: "folgt (185)" ((186) meant). PDF 447: (190) "|J_N(Φ(x)) = Φ(x)|" ("=" for "−").

## Faint marks kept at their sensible reading (not questions)

- Full stops printed at mid-height (like centred dots) after fractions and displays: PDF 382, 383, 386, 388, 393, 397, 410, 412, 437 — read as full stops.
- PDF 405: the T of T_N in "f(x) − T_N(x)" is damaged. PDF 412: a stray mark after "gewählt wird,". PDF 427: the wide display runs into both margins of the page.
- PDF 441: Z printed italic once ("ungleichmäßig gegen Z(x)"), elsewhere sans serif; written `\mathsf{Z}` throughout, comment at the place.

## Other judgments

- Unlabelled italic statements set as results ("der Satz:", "folgendes:") are `theorem`s (21); the three letter-spaced "Hilfssatz:" heads are `lemma`s. PreTeXt prints headings/numbers the original lacks (accepted by the standing rules). Upright statements introduced as Satz (PDF 394 "Sind s, s' …") also `theorem`.
- Two letter-spaced run-in words ("Einfachstes Beispiel:", PDF 383) are `em`; "keiner" spaced inside an italic sentence (PDF 381) left in the surrounding `em` (comment).
- Formulas set on their own line inside footnotes (PDF 412, 414, 442) are inline `m` (a footnote holds no display), with a comment.
- On PDF 431 the indented paragraph "Da für jedes ν …" commenting condition 2) is a second paragraph of list item 2).
- The nine combinations on PDF 442 (three centred rows) are a `tabular`.
- Sans-serif capitals: points A, A', A* and the bound A (PDF 391-392), the functions X, Z (PDF 439-442) are `\mathsf{…}`; the angle sign (PDF 391) is `\sphericalangle`; base-n logarithms ⁵log, ²log are `{}^5\!\log`, `{}^2\!\log`.
- Figures 1-3 have only the label "Fig. n." in the original: `<caption/>` empty; references "Fig. 1" etc. are `xref text="custom"`. Fig. 2 shows no point B although the text cites BC₁ (as printed).

## Page references (original page → target)

S. 373 → eq (1) area; S. 374 → `faber-1910-p-falsches-ziel`; S. 380(-381) → `faber-1910-p-rektifizierbarkeit` / `faber-1910-zusammenstellung`; S. 382-383 → `p-obere-grenze`; S. 383(-384) → `p-streiche` / `p-innerer-punkt`; S. 385 → `p-xi-xiprime`; S. 386 → `p-dilatation`; S. 388-389 → `p-klassen`; S. 403 → eq (79); S. 405 → eq (89); S. 406-407 → eq (91); S. 408 → `ref-s408` (from § 1) and `p-keine-guenstigere` (from § 6); S. 409 → `p-frage-2`; S. 410 → eq (101); S. 411 → eq (103) (the cited sentence ends that paragraph); S. 413 → `p-schliesst`; S. 418 → `hilfssatz-128`; S. 420 → `hilfssatz-logdelta` (and eq (132) for "Seite 420"); S. 421 → eq (142); S. 422 → `satz-rektifizierbar-interpolation`; S. 423 → `ref-s423`; S. 424 → eq (148); S. 425 → eq (151a) / eq (150); S. 427 → `faber-1910-bed-3` (list item 3); S. 432/433 → eq (170); S. 435-437 → `p-funktion-x`; S. 440 → eq (184). Where the citation stands inside a display ((166) "Bed. 3), S. 427") it stays text with a comment.

References outside the book (Faber's first paper, Math. Ann. Bd. 65/66; Steinitz Bd. 52; Kneser Bd. 58; Lebesgue's Leçons, etc.) are footnote or prose text; none points to another entry of this volume.

## Conventions to add

1. **Σ with the summation letter printed beside the sign** and the limits above/below (Σ₁^∞ with ν at its side): written `\sum_{\nu=1}^{\infty}` (index joined to the lower limit). Where the printed lower limit is itself an equation (PDF 440 "k = 1") it is written as printed, without adding ν.
2. **Upper/lower limits** `\mathop{\overline{\lim}}`, `\mathop{\underline{\lim}}`; both bars `\mathop{\overline{\underline{\lim}}}`. Upper/lower derivative quotients with the bar over dy / under dx as printed: `\frac{\overline{dy}}{dx}`, `\frac{dy}{\underline{dx}}`.
3. **Sans-serif capitals** in formulas → `\mathsf{}`.
4. **Full stop printed at mid-height** after a fraction → a full stop (comment at the place).
5. **Prescript base of a logarithm** (⁵log) → `{}^5\!\log`.
6. **Hand-labelled equations after a broken run**: once a printed run repeats or skips a number, tag every later label by hand (this entry from PDF 397).
