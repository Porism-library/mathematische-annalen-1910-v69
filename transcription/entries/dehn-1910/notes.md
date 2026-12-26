# Notes: dehn-1910 — M. Dehn, Über die Topologie des dreidimensionalen Raumes

Printed pp. 137–168, PDF 141–172. File: `source/entries/dehn-1910.ptx`. Figures: `assets/dehn-1910-figure-{1..16}`.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: transcribed page by page. Prose from the OCR checked against the page image; every formula
  read from zooms (300 dpi, 450–600 dpi where subscripts were dense). Page comments
  `<!-- page N (PDF M) -->` at every printed page.
- Figures: 16 crops with `./scan crop`, each checked by rendering the PDF crop; descriptions written from
  the pictures. Nothing redrawn.
- Pass 3: `./scan validate` is clean, and every reference has a target.
- Display count per page checked against the scan (PDF 144: 3, 145: 2, 146: 1, 147: 1, 148: 1, 150: 2,
  158: 3, 159: 3, 160: 1, 161: 3, 162: 3, 163: 2, 164: 2, 165: 3, 167: 2, 168: 2; other pages none). The
  file has the same number on each page.
- No macros added to `main.ptx`.

## Structure decisions (reviewer, please check)

- **Inhalt and Einleitung** (PDF 141–143) are in the chapter's `introduction`, so the Kapitel keep the
  numbers I, II, III (as sections 1, 2, 3). PreTeXt allows no titled `paragraphs` in an `introduction`, so
  both headings, "Inhalt." and "Einleitung.", are paragraphs of their own (as in koebe-1910). The xref
  target for "Einleitung" is that heading paragraph.
- Kapitel → `section`, § → `subsection` (as bernstein-1910 does), §§ restarting in each Kapitel as printed.
- Unheaded italic statements are theorem-like blocks (rule 8): eight `theorem`s, the Lemma as `lemma`,
  "Zusatz." as `corollary` titled "Zusatz" (PDF 156), "Definition:" as `definition` (PDF 157), and the
  statement after "Daraus folgt:" as `corollary` (PDF 171). Satz 1 and Satz 2 (PDF 162) are `theorem`s
  without titles; every reference to them is an xref with the printed words "Satz 1", "Satz 2".
- The "Zusatz" block holds two paragraphs: the lead-in "Wir werden das Lemma noch in folgender Form
  gebrauchen:" (upright on the page) and the italic statement. PreTeXt sets both italic.
- The item number "1." of the italic statement on PDF 149 is kept as the first characters of the theorem's
  statement, so that "2." on PDF 150 still follows it.
- Proofs are never headed "Beweis" in this article, so the arguments after the blocks are plain
  paragraphs, not `proof`s.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Kapitel I | section 1 | dehn-1910-kap-1 |
| Kapitel II | section 2 | dehn-1910-kap-2 |
| Kapitel III | section 3 | dehn-1910-kap-3 |
| Kap. I, § 1–§ 3; Kap. II, § 1–§ 5; Kap. III, § 1–§ 2 | subsections (unnumbered at this division level) | dehn-1910-kap-K-art-N |

Every in-entry reference to them ("Kap. I, § 2", "Kapitel III", "§ 3", "im dritten Paragraphen",
"nächsten Paragraphen", "letzten Kapitel", …) is an xref with the printed words as custom text.

## Figure numbering

The icosahedral group diagram on PDF 149 is printed **"Fig. 7."** and the text calls it "Figur 7", although
it comes before Figs. 1–6 (PDF 153–156) and Fig. 8 follows on PDF 160. (The survey lists it as "Fig. 1".)
Kept as printed: its xml:id is `dehn-1910-fig-7` and the text's references read "Figur 7". PreTeXt numbers
figures by position, so the build shows it as Figure 1 and Figs. 1–6 as Figures 2–7 (Figs. 8–16 agree).
All figure references in the text are custom-text xrefs with the printed words, so the prose still reads
"Fig. 1", "Figur 7", etc. A reviewer may want to decide whether the build should hand-label figures.

## Page references

- Einleitung "(S. 145)" (PDF 142) → Fig. 7 (`dehn-1910-fig-7`), the known group diagram on p. 145.
- Einleitung "(S. 159)" (PDF 142) → Kap. II § 5 (`dehn-1910-kap-2-art-5`), which begins on p. 159.
- PDF 148: "s. das Gruppenbild für die Ikosaedergruppe mit Spiegelung S. 145" → Fig. 7. Note: page 145
  holds the diagram of the icosahedral group (60 elements) itself, while the group "mit Spiegelung" is
  that of PDF 165–167 (p. 161 ff.). Kept as printed, linked to what p. 145 holds.
- PDF 157: "(s. S. 148)" → the paragraph 2. b) on p. 148 (`dehn-1910-singulaere-strecken`), where
  singular segments ending inside E_2' are excluded.
- PDF 164: "(s. S. 159)" for the Poincaré space → the paragraph that defines "Poincarésche Räume", which
  begins on p. 158 and defines them on p. 159 (`dehn-1910-poincaresche-raeume`).
- PDF 163: "Kapitel III, § 3" — Kapitel III has only §§ 1–2. Left as plain text (no xref) with a comment
  naming § 1 (`dehn-1910-kap-3-art-1`), where the fundamental group of an M_3 is constructed.

## Readings a reviewer should check (each zoomed; kept as the page shows)

- PDF 145, last display: the first factor of the third expression reads a_{k_1}^{-ε_2} (the sense would
  want a_{k_2}); its subscript has the short "1" of the factor beside it. Comment in the source.
- PDF 145: "+a_{k_l} oder −a_{k_l}" at the end of the K² labelling: tall l, as in S_1 ≡ … a_{k_l}^{ε_l}
  (the cyclic shift starting at k_2 would end at k_1).
- PDF 145: the complex is "C_1^G" (superscript G) and "C̄_1^1" with a bar over C; later "C_1^1" without bar.
- PDF 146: capital "K" in "Möge also K eine geschlossene Kurve sein", then k′ = dkd⁻¹ and "mit k selbst".
- PDF 146: "S_1, ⋯, S_2, ⋯" and "Komplexes C_2^i" (C_1^i everywhere else) — both clear at 600 dpi.
- PDF 147: "in einen C_1^l" (l, not i).
- PDF 147: "die Werte 1, 2, ⋯, n" (italic n; ∞ might be meant).
- PDF 148: a_2^3 = 1 (old-style 3; the OCR read 2).
- PDF 150, first display: k = k′ = a_{k_1}^{ε_1} ⋯ a_{k_2}^{ε_2} ⋯ a_{k_n}^{ε_μ}: the last exponent looks like
  ε_μ while the text after says ε_1, ⋯, ε_n. Kept as read; uncertain at this resolution.
- PDF 150: "gegegeben" — "ge-" at the line end followed by "gegeben" (printer's doubling).
- PDF 155/156: the curve "Π" (Greek capital, upright in the text, italic in Fig. 5).
- PDF 159: "Jede Kurve L auf F_h"; "mit denselben erzeugenden Relationen" (probably "Operationen" meant).
- PDF 161: G_K in the display but "G_k" in the italic sentences; "S_1 = S_2 = ⋯ = S_n = 1" although there
  are n − 1 relations S_1, …, S_{n−1}.
- PDF 162, 164: the group "{S^α}" — read as α (round, with a tail) at 600 dpi; "a" is not excluded.
- **PDF 164, the subscripts of the inverses** in S_𝔄 = C_1C_2C_3C_2⁻¹C_2⁻¹C_2⁻¹, S_ℜ = C_1C_2C_3C_2⁻¹C_2⁻¹ and
  relation 4) C_1C_2C_3C_2⁻¹C_2⁻¹ = 1: the subscripts are worn. At 450–600 dpi they look like the 2 of
  C_2 and not like the taller 4 of C_4⁻¹ in relations 1)–3) on the same line; relation 8) on PDF 167 also
  ends in C_2⁻⁵. Transcribed as 2. The mathematics (relations 5)–7) with C_4) might suggest C_4; a
  reviewer with a better scan should look. This changes the mathematics if wrong.
- PDF 164: "fahren so for." (printed without t).
- PDF 165: relation 6) C_2^5 C_4^{-3} (old-style 3, could be read 8; 3 fits relation 5)); a speck above
  the second C in 7).
- PDF 168: new relation C_1C_4C_2C_5C_3C_2^{-4} = 1 (subscript of the last factor read as 2).
- PDF 169: "An Σ_2^2 heften" (Σ_3^2 before and after); S_3′ (prime) in the first lines, S_3^1 later.
- PDF 170: "Dem C_2 entspricht"; PDF 172: "daß keine diese Flächen", "G_N" without subscript, and the
  sphere "K" beside "K_2" — all as printed.
- PDF 172: E_3^i and E_3^a (innen/außen): the superscript read as italic a.

## Faint marks kept at their sensible reading (comments in the source)

PDF 151 a raised dot in "nicht·mehr"; PDF 154 a dot after "Auf" at a line end; PDF 155 a comma-like speck
after "der"; PDF 159 a raised dot in "in·dieser"; PDF 165 a dot over C in 7).

## What looks wrong in the original (kept as printed)

- "gewönlichen" (PDF 143), "gegegeben" (PDF 150), "for" (PDF 164).
- "Fig. 7" printed out of sequence (PDF 149).
- "Kapitel III, § 3" (PDF 163) — no such §.
- "Kapitel 1, § 2" with an Arabic 1 (PDF 171), elsewhere "Kapitel I".

## Conventions used and to add

- Used: \geqq (i ≧ r, PDF 147), \neq for the crossed sign (A ≠ B, h ≠ i), \nu for integer coefficients
  and counts (ν_i, ν_0, ν_1), \alpha vs a by shape.
- **Conventions to add:** Fraktur capitals in Dehn: 𝔍 `\mathfrak{J}`, 𝔄 `\mathfrak{A}`, ℜ `\mathfrak{R}`;
  bold italic A of a relation system `\boldsymbol{A}`; ordinal "4^ten" written "4ten" in text (PreTeXt has
  no superscript in text; PDF 165).
- "Nicht-Euklidischen" keeps its hyphen: it falls at a line end every time (PDF 142, 168, 169), but the
  capital E shows a compound written with a hyphen.

## References to other entries

None. External citations stay as printed text.
