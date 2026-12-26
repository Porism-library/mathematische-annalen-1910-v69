# Manifest: koebe-1910

Paul Koebe, *Über die Uniformisierung der algebraischen Kurven. II.*, Mathematische Annalen 69,
printed pages 1–81, PDF pages 5–85. Root element `chapter`, `xml:id="koebe-1910"`.

## 1. Front matter

- Title as printed: "Über die Uniformisierung der algebraischen Kurven. II." (PDF 5).
- Byline: "Von Paul Koebe in Göttingen." → `<author>Paul Koebe</author>`; the place is kept in a comment.
- No date, abstract, keywords or acknowledgements. The article opens with its own
  "Inhaltsverzeichnis" (PDF 5–6), transcribed as the chapter's `introduction` (a list with the
  printed page numbers, each entry an `xref` to its division).

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| Inhaltsverzeichnis | introduction | koebe-1910-inhaltsverzeichnis | 5–6 |
| A. Einleitung | section 1 | koebe-1910-a | 6–10 |
| B. Erster (analytischer) Teil … | section 2 | koebe-1910-b | 10–43 |
| § 1 Problemstellung | subsection | koebe-1910-art-1 | 10–11 |
| B, I. Fundamentalbereich und Wertegebiet … | subsection | koebe-1910-b-i | 11–28 |
| § 2 – § 4 | subsubsection | koebe-1910-art-2 … art-4 | 11–28 |
| B, II. Die charakteristische Signatur … | subsection | koebe-1910-b-ii | 28–43 |
| § 5 – § 10 | subsubsection | koebe-1910-art-5 … art-10 | 28–43 |
| C. Zweiter (synthetischer) Teil … | section 3 | koebe-1910-c | 44–84 |
| § 11 | subsection | koebe-1910-art-11 | 44–46 |
| C, I. Existenz … des Schottkyschen Typus (Problem b) | subsection | koebe-1910-c-i | 46–69 |
| § 12 – § 17 | subsubsection | koebe-1910-art-12 … art-17 | 46–69 |
| C, II. Vollständige Erledigung … | subsection | koebe-1910-c-ii | 69–84 |
| § 18 – § 20 | subsubsection | koebe-1910-art-18 … art-20 | 69–84 |
| D. Schlußbemerkungen | section 4 | koebe-1910-d | 84–85 |

The §§ are numbered straight through the article; § 1 and § 11 sit directly under parts B and C,
the others under B, I / B, II / C, I / C, II, so the § divisions fall at two different depths.

Run-in heads in § 3: "Erste Methode zur Bestimmung der viereck-förmigen Fundamentalbereiche"
(koebe-1910-erste-methode), "Zweite Methode …" (koebe-1910-zweite-methode): `paragraphs`.

## 3. Numbered and unnumbered blocks

| printed | class | xml:id | PDF |
|---|---|---|---|
| Problem: (§ 1) | problem | koebe-1910-problem-uniformisierung | 11 |
| Satz: (ring domains) | theorem | koebe-1910-satz-ringgebiete | 25 |
| Hilfssatz: (areas) | lemma | koebe-1910-hilfssatz-flaecheninhalte | 25–26 |
| Unitätssatz | theorem | koebe-1910-unitaetssatz | 29 |
| Hilfssatz I (Verzerrungssatz für lineare Funktionen) + Beweis | lemma | koebe-1910-hilfssatz-i | 30–31 |
| Hilfssatz II | lemma | koebe-1910-hilfssatz-ii | 31–32 |
| Anmerkung | remark | koebe-1910-anmerkung-hilfssatz-ii | 33 |
| Hilfssatz III + Beweis | lemma | koebe-1910-hilfssatz-iii | 33–34 |
| Hilfssatz IV | lemma | koebe-1910-hilfssatz-iv | 34–35 |
| Anmerkung 1, Anmerkung 2 (§ 10) | remark | koebe-1910-anmerkung-1, -2 | 43 |
| general problem (§ 11, italic, no heading) | problem | koebe-1910-problem-allgemein | 44 |
| Problem a., b., c. | problem | koebe-1910-problem-a, -b, -c | 44–45 |
| Aufgabe: (§ 13) | problem | koebe-1910-aufgabe-abbildung | 47 |
| § 14 Hilfssatz I–VI | lemma | koebe-1910-art-14-hilfssatz-i … -vi | 50–57 |
| Geometrische Formulierung des Hilfssatzes III | paragraphs | koebe-1910-art-14-geometrische-formulierung | 52–53 |
| proof of § 14 Hilfssatz III | proof @ref | — | 53–54 |
| Anmerkung (§ 14) | remark | koebe-1910-art-14-anmerkung | 56 |
| Abbildungsaufgabe: (§ 17) | problem | koebe-1910-abbildungsaufgabe | 65 |
| Ein allgemeines Konvergenzprinzip + Beweis | theorem | koebe-1910-p71 | 75–77 |
| Lemma + Beweis | lemma | koebe-1910-lemma-gleichmaessige-konvergenz | 78–79 |
| theorem of § 20 (italic, no heading) | theorem | koebe-1910-satz-uniformisierende-kraft | 82 |
| Anmerkung (§ 20) | remark | koebe-1910-art-20-anmerkung | 84 |

Roman-numbered Hilfssätze take the numeral as `title` (the porism XSL shows it as the number).

Displays with printed labels: only inside proofs of § 14 (each proof restarts at (1)):
koebe-1910-eq-14-i-1, -i-2, -ii-1 … -ii-4, -iv-1, all `\tag{n}`.

Figures 1–18: koebe-1910-fig-1 … fig-18, images `koebe-1910-figure-1` … `-18`.
Fig. 5, 6, 8, 9 have printed captions; the others print only "Fig. n".

Footnotes: koebe-1910-fn-1 … fn-67 (printed marks *, **, ***, †, †† restart on each page).

## 4. Numbering

Journal volume (`porism.numbering="article"`). No printed equation run; the § 14 labels are hand
`\tag`s. Figures distinct, numbered 1–18 as printed.

## 5. Macros and notation

No macros added. Forms used throughout: `\Phi_0` (Fundamentalbereich), `\varphi_0` (elementary
domain), `\Psi_0`, `\psi_0`, `\bar{t}`, `\bar{T}`, `\bar{S}`, `\bar{\bar{S}}`, `F^{(\infty)}`,
`\Phi^{(n,n_0)}`, `\mathfrak{R}` (Reeller Teil), `\mathsf{M}` (sans-serif bound on PDF 35),
`\operatorname*{Max}`, `\leqq`/`\geqq` per conventions, `\lim\limits_{n=\infty}`,
signatures as `\left(F\;\begin{matrix}…\end{matrix}\right)`.

## 6. Bibliography

None as a list; works are cited in footnotes (Koebe's own I–VI and [I]–[XIII], Klein, Schottky,
Fricke–Klein, Poincaré, Hilbert, Bieberbach, Freundlich, Courant, König, Cecioni, …).

## 7. Figures

18 line drawings, cropped from the scan with `./scan crop` (boxes in points):
1, 2 (PDF 15); 3, 4 (16); 5, 6 (17); 7, 8 (18); 9 (20); 10 (39); 11 (40); 12 (44);
13, 14 (45); 15, 16 (71); 17, 18 (73).

## 8. Render risks

`\mathfrak{R}`, `\mathsf{M}`, `\mathop{{\sum}'}`, `\operatorname*{Max}`, `\begin{matrix}` inside
`\left( … \right)`.

## 9–11. Unreadable / looks wrong / judgments

See notes.md.
