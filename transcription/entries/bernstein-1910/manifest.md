# Manifest: bernstein-1910

Serge Bernstein, *Sur la généralisation du problème de Dirichlet. (Deuxième partie.)*,
Math. Ann. 69, printed pages 82–136 (PDF 86–140). In French.

## 1. Front matter

- Title as printed: "Sur la généralisation du problème de Dirichlet." with "(Deuxième partie.)" below (PDF 86).
- Byline: "Par Serge Bernstein à Charkow (Russie)." → `<author>Serge Bernstein</author>`, byline in a comment.
- No abstract, date, keywords. The opening paragraphs before Chapter I are an `introduction`.

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| (untitled opening) | introduction | bernstein-1910-introduction | 86 |
| I. Nouvelle étude de l'équation r+t=f(x,y,z,p,q) | section | bernstein-1910-chapitre-1 | 87 |
| § 1–§ 4 | subsection, empty title | bernstein-1910-art-1 … art-4 | 87–94 |
| II. Étude générale des équations linéaires du type elliptique | section | bernstein-1910-chapitre-2 | 95 |
| § 5–§ 13 | subsection | bernstein-1910-art-5 … art-13 | 95–118 |
| Chapitre III. Théorie générale des équations du type elliptique | section | bernstein-1910-chapitre-3 | 119 |
| § 14–§ 20 | subsection | bernstein-1910-art-14 … art-20 | 119–135 |
| IV. Conclusions générales | section | bernstein-1910-chapitre-4 | 135 |
| § 21–§ 22 | subsection | bernstein-1910-art-21, art-22 | 135–140 |

§§ are numbered straight through the article (1–22) across the chapters.

## 3. Numbered and unnumbered items

Blocks (all unnumbered in the original except the lettered theorems):

| printed | class | xml:id | PDF |
|---|---|---|---|
| Lemme (§ 1) | lemma | bernstein-1910-lemme-1 | 87 |
| Lemme (§ 7) | lemma | bernstein-1910-lemme-2 | 98 |
| Lemme (§ 10) | lemma | bernstein-1910-lemme-3 | 110–111 |
| Lemme (§ 14) | lemma | bernstein-1910-lemme-4 | 119 |
| Théorème A | theorem, title "A" | bernstein-1910-theoreme-a | 130 |
| Théorème B | theorem, title "B" | bernstein-1910-theoreme-b | 130 |
| Théorème (§ 19) | theorem | bernstein-1910-theoreme-19 | 131 |
| Théorème C | theorem, title "C" | bernstein-1910-theoreme-c | 135 |
| Théorème (§ 22) | theorem | bernstein-1910-theoreme-22 | 139 |

Equations: labels are printed at the left. The run is irregular: (1) in the introduction, (1) again in § 1,
(1 bis), then (4)–(8); chapter II (9)–(32) with (9 bis), (11'), (16'), (16''), (19 bis), (20 bis), (22 bis),
(23 bis), (25 bis), (31'); several labels printed twice ((10), (14), (17), (23), (29), (9 bis)); chapter III
uses (2), (3), (3 bis), (3') and continues (33)–(40) (with (35) before (34), (40) before (39), (36 bis));
chapter IV reprints (2). Every label is therefore written by hand with `\tag{...}` and `xml:id`
`bernstein-1910-eq-<chapter>-<label>` (`-again` for a label printed a second time, `bis`, `prime`, `second`
for the variants). No display uses `number="yes"`.

Footnotes: 16, marks *), **), ***) restarting on each page; ids bernstein-1910-fn-1 … fn-16.

## 4. Numbering

Journal volume (`porism.numbering="article"`); no change to the publication file.

## 5. Macros

None added. Notation: `\leqq`/`\geqq` (book convention), `\varrho` for the radial coordinate ϱ,
`\varkappa` for ϰ (PDF 113–115), `\varphi`, `\varepsilon`, `\Gamma_{OAa}` for the contours of the normal-series
theory, `[f]^{(0,1)}_{R_1' r_1'}` for the normalised trigonometric moduli, `\{z\}_{0,1}` for trigonometric moduli,
`\operatorname{arctg}`.

## 6. Bibliography

No bibliography; citations are in footnotes and text (Math. Ann. 59, 62; Picard, Traité d'analyse;
Acta Mathematica 25; Comptes Rendus; Communications de la Société Mathématique de Charkow; Ann. Sc. de l'École
Normale Sup.). Kept as printed with `pubtitle`.

## 7. Figures and tables

None.

## 8. Render risks

`\tag{$1^{\text{bis}}$}`-style tags; `\varkappa`; long multi-line displays on PDF 120, 124–126.

## 9. Unreadable

Nothing unreadable.

## 10–11. What looks wrong in the original, judgments

See notes.md.
