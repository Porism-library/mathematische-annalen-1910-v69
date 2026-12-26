# Notes: koebe-1910

Paul Koebe, *Über die Uniformisierung der algebraischen Kurven. II.*, Math. Ann. 69, pp. 1–81
(PDF 5–85). File: `source/entries/koebe-1910.ptx`.

## What was done

- Pass 1: read the OCR of every page with the page images. The manifest
  (`manifest.md`) lists the divisions, blocks, figures, footnotes and notation.
- Pass 2: transcribed the entry page by page. The prose comes from the OCR, checked line by line
  against 270–300 dpi zooms of every page. All mathematics is read from the zooms; subscripts and
  relation signs were checked at 400–600 dpi where they were dense. There is a page comment at the start of
  every printed page, 1–81. 18 figures are cropped with `./scan crop` (assets
  `koebe-1910-figure-1` … `-18`), each with a description. No macros were added to `main.ptx`.
- The entry stops at the end of the "Schlußbemerkungen" on p. 81 (PDF 85). The "Berichtigung"
  below the rule on that page is the next entry (koebe-1910-2) and is left out.
- Pass 3: `./scan validate` gives a clean schema check and reports "references: every one has
  its target". The exit status is still 1 because of four `validation-plus` warnings
  (Unicode quotes in the placeholder *titles* of brouwer-1910-3, klein-1910, schweitzer-1910,
  brouwer-1910-5). Those come from other entries' files, which this job may not touch. My file
  raises no messages.
- Displays: while writing I matched every display on every page with an `md`. I did not
  re-count them in a separate pass.

## Renumbered divisions

PreTeXt cannot keep the lettered parts or the Roman sub-parts. I renumbered them; every reference
to them, in the contents list and the text, is an `xref` with the printed label as custom text:

| printed | PreTeXt | xml:id |
|---|---|---|
| A. Einleitung | Section 1 | koebe-1910-a |
| B. Erster (analytischer) Teil | Section 2 | koebe-1910-b |
| B, I. | Subsection 2.2 | koebe-1910-b-i |
| B, II. | Subsection 2.3 | koebe-1910-b-ii |
| C. Zweiter (synthetischer) Teil | Section 3 | koebe-1910-c |
| C, I. | Subsection 3.2 | koebe-1910-c-i |
| C, II. | Subsection 3.3 | koebe-1910-c-ii |
| D. Schlußbemerkungen | Section 4 | koebe-1910-d |
| § 1, § 11 | subsections 2.1, 3.1 | koebe-1910-art-1, koebe-1910-art-11 |
| § 2–10, § 12–20 | subsubsections | koebe-1910-art-N |

The §§ fall at two depths: § 1 and § 11 sit directly under B and C, the others under B, I, B, II,
C, I and C, II. All § ids have the form `koebe-1910-art-N`, so with
`porism.section-number="printed"` sections and subsections would show "§ N". Note that that
template matches only `section|exercises|subsection`, **not `subsubsection`**. A reviewer may
want to extend it, or to restructure the divisions.

## Conventions to add

- Sans-serif upright capital M used as a bound (PDF 35, Hilfssatz IV): `\mathsf{M}`.
- Fraktur R for "Reeller Teil" (PDF 51): `\mathfrak{R}`.
- Koebe's signature symbol: `\left(F \;\begin{matrix} … \\ … \end{matrix}\right)`.
- A sum with a prime, Σ′ (PDF 35): `\mathop{{\sum}'}_{…}`, since MathJax lacks `\sideset`.
- "Max" with limits below (PDF 32): `\operatorname*{Max}\limits_{l_0}`.
- `\lim\limits_{n=\infty}` for the printed "lim" with "n = ∞" below.
- A "§ N" printed as a division heading with a footnote on the title: the note hangs on the
  first words of the division's text, with a comment.

## Judgments a reviewer should check

1. **Contents list (PDF 5–6)**: the `introduction`, with "Inhaltsverzeichnis." as a plain
   paragraph and nested `ul marker=""` lists, keeping the printed page numbers.
2. **Part subtitles** (B: "Definition der … Variabelen"; C: "Existenz der … Variabelen", PDF 10,
   44) are joined to the part's title after a full stop.
3. **Unheaded statements set as blocks**: the general problem of § 11 (PDF 44) and the theorem of
   § 20 (PDF 82) are printed in italics with no heading. I marked them up as `problem` and
   `theorem`.
4. **Konvergenzprinzip and Lemma (PDF 75–79)**: in print the Lemma and its Beweis lie inside the
   Beweis of the Konvergenzprinzip. PreTeXt cannot nest a lemma in a proof, so the proof of
   the Konvergenzprinzip ends at "…des folgenden Satzes." and the Lemma (with its proof) follows
   as a separate block.
5. **Proof of § 14 Hilfssatz III** is a `proof` with `@ref`, because the "Geometrische Formulierung"
   paragraph comes between the lemma and its proof (PDF 52–53).
6. **Hilfssatz names in parentheses** ("Verzerrungssatz für lineare Funktionen", "… für
   analytische Funktionen", PDF 30, 54) are each a `creator`. The Roman numeral is the `title`.
7. **Footnotes on headings** (§ 3, § 4, § 17, Problem a/b/c, Abbildungsaufgabe, Hilfssatz IV of
   § 14, Beweis of the Konvergenzprinzip) hang on the first word of the text that follows, with
   a comment at each.
8. **Footnotes printed on a display** (PDF 28, 32) follow the display, since `md` takes no `fn`.
9. **Two footnotes continue onto the next page** (PDF 6→7, 9→10, 17→18, 74→75). Each is one `fn`
   with a page comment inside it.
10. **Page references** ("pag. 18", "pag. 27", "pag. 41", "pag. 71", "pag. 76", …) are `xref`s to the
    paragraph, block or footnote they mean, with the printed words as text. The ids
    `koebe-1910-p18`, `-p34`, `-p71` (= the Konvergenzprinzip) and `-p76` name those targets.
11. **f n_ν (PDF 77–78)**: these pages print the index of f on the line ("f n_ν^{(2)}(P_1)"),
    while PDF 75 prints f_{n_1}(x). I wrote `f_{n_\nu}` throughout, which changes only the typography.
12. **Small subscripts on PDF 51** (proof of § 14 Hilfssatz I): the ϱ₁ and ϱ₂ subscripts in (1)
    and (2) are at the limit of legibility. Read as M_{ϱ₂} > M_{ϱ₁} and M_{ϱ₂} < 1/ϱ₂ + M̄_{ϱ₂},
    the only reading consistent with the text ("ϱ₂ < ϱ₁", "wegen (1)").
13. **Spaced (gesperrt) proper names** (Schottky, Klein, Schwarz-Neumann, Cauchy, …) are `<em>`,
    as are italic words.
14. **The letter ν** (Zweieck exponents, Signatur, § 19–20) is read as Greek ν throughout: its
    shape is the round Greek form and it pairs with μ. Per the conventions file, v/ν is not
    settled for the book, so **flag**: all ν in this entry (PDF 13, 15, 28–29, 44, 69–70, 74,
    77–79, 82–84). The v of "v = e^{uπi/ω}" (PDF 22) and the v of "u + iv" (PDF 49–50) are read
    as Latin v.
15. **Fig. 15 and 16**: printed side by side, set here as two figures in a row. Fig. 5 is placed
    after the paragraph it sits beside. Fig. 8 (printed on PDF 18) is placed after the next
    paragraph (PDF 19).
16. **Figure captions**: Fig. 5 "Erster Viereckstypus (Schottkyscher Typus)", Fig. 6 "Zweiter
    Viereckstypus mit zugehörendem zweifach zusammenhängendem Gürtel", Fig. 8 "Dritter
    Viereckstypus", Fig. 9 "Vierter Viereckstypus" were each read on a 300–400 dpi zoom
    (PDF 17, 18, 20). The printed captions end with a full stop, which is left out. survey.yml
    lists the captions of Figs. 5, 8 and 9 as empty, which is wrong.

## What looks wrong in the original (kept as printed)

- PDF 19: "Durch Anwendung der Substitutionen S₁′, S₂′², S₃′³, …": S₂′, S₂′², S₂′³ is meant.
- PDF 24: "so wählen, das jede derselben" ("das" for "daß").
- PDF 26: the areas are Ī, Ī′ in the text and J̄, J̄′ in the display that follows.
- PDF 29: "uud" ("und", a turned n).
- PDF 32: "die das Gebiet G₁ in G_α überführende": G₀ is meant.
- PDF 38: "Ist S₂ irgend eine … Seitenzuordnung, so wird … durch S⁻¹S₁S dargestellt" (S₂ and S₁ disagree).
- PDF 42: the third formula, t̄(t₀) = … + Σ^{(3)} t̄(t)/(t−t₀) dt, has neither 1/(2πi) nor ∫ in its
  second term, unlike the two before it.
- PDF 43: "mittels des in § 33 definierten Untergruppenprozesses": the process is defined in § 9.
- PDF 45: Problem b ends "… ausgeführt werden" with no full stop before "S. Figur 13."
- PDF 46: "endlich-vielbättrigen".
- PDF 50: "Die vollständige Begrenzung der Fläche B liegt …": B′ is meant.
- PDF 51: in "M_{ϱ₁} < 1/ϱ₂ + ϱ₂/ϱ₁ (M_{ϱ₁} + 1/ϱ₂)" the last term should be 1/ϱ₁ for the next line to follow.
- PDF 52: "Δ_{ϱ₁} < 2/ϱ₂ + q(2/ϱ₂ + Δ_{ϱ₁})": 2/ϱ₁ inside the parentheses would match the lines
  around it.
- PDF 53: "die Funktion z = f(z)".
- PDF 56: the conclusion of the proof of Hilfssatz IV prints "Größe Q₂ … |f′(z)| < Q₂", where the
  argument (existence of Q₁) needs Q₁ and ">". Zoomed at 600 dpi: the subscript is a 2.
- PDF 58: "in Exemplare F^{(0)}", where elsewhere the copies are F₀.
- PDF 59: "gemäß dem Hilfssatze VI (pag. 14)": Hilfssatz VI is on p. 53.
- PDF 60: "Σ_κ (s_κ^{n,n})²" with no parentheses on the superscript, unlike the line after it.
- PDF 61: "Begrenzunglinien".
- PDF 82: "Begrenzugslinie".
- PDF 83: "Diese Funktion t kann nicht …": t̄ is meant.
- The contents prints "§ 9 … Vorbemerkungen" where the heading has "Vorbereitungen" (PDF 5, 37),
  and "Variabelen" where some headings have "Variablen". Each is kept where it is printed.
- PDF 6 (contents, § 20): "der verschiedenenTypen" is printed with no space.

## Faint or broken marks (kept at their sensible reading)

- PDF 5 (contents § 4): the r of "der" is broken.
- PDF 21: the first n of "annimmt" is broken.
- PDF 32: the t of "Betrag" looks like an f.
- PDF 49: the a of "Maximal-" is broken.

## Not settled / unreadable

Nothing is marked UNREADABLE. The open points are judgments 12 and 14 above.

## Validation

`./scan validate`: the RELAX-NG schema check has no messages, and every reference
has its target. The validation-plus stylesheet still gives four warnings, and none of
them is in this entry's file. They are typed curly quotation marks in the titles of
other entries, which this job may not edit:
- `entries/brouwer-1910-3.ptx`, chapter title („ … “)
- `entries/klein-1910.ptx`, chapter title (Gauß’)
- `entries/schweitzer-1910.ptx`, chapter title (Grassmann’s)
- `entries/brouwer-1910-5.ptx`, chapter title („ … “)
Those entries' jobs need to fix them (`<q>`, or an apostrophe U+0027).
`source/entries/koebe-1910.ptx` has no typed quotation marks.
