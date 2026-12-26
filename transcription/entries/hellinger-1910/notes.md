# Notes: hellinger-1910

Hellinger and Toeplitz, "Grundlagen für eine Theorie der unendlichen Matrizen.", printed pp. 289–330, PDF 293–334.

## What was done

- Pass 1: read the OCR of all 42 pages, viewed every page image once, wrote `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/hellinger-1910.ptx`, from the title on PDF 293
  to the closing rule on PDF 334 (Haar starts on PDF 335). Prose from the OCR, checked against the page images;
  every display and every dense inline formula read on zooms (300 dpi, 600 dpi where a sign or prime was in doubt).
  Page comments `<!-- page N (PDF M) -->` at every printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`. No figures.

Contents: 2 sections (Kapitel), 12 subsections (§§), 41 footnotes, the Inhaltsübersicht as a list with links,
20 theorems and 1 corollary, 15 definitions, 4 remarks, 2 proofs, 49 hand-tagged display labels
(Einleitung 4, § 1 1, § 2 4, § 3 5, § 7 2, § 9 17, § 10 16), no `number="yes"`.

## Renumbered divisions

The §§ run 1–12 straight through the two Kapitel. PreTeXt numbers subsections within each section, so:

| printed | PreTeXt (book numbering) | xml:id |
|---|---|---|
| Erstes Kapitel | section 1 | hellinger-1910-kap-1 |
| § 1 – § 8 | subsections 1.1 – 1.8 | hellinger-1910-art-1 … art-8 |
| Zweites Kapitel | section 2 | hellinger-1910-kap-2 |
| § 9 – § 12 | subsections 2.1 – 2.4 | hellinger-1910-art-9 … art-12 |

The ids follow the `<entry>-art-<n>` pattern, so `porism.section-number="printed"` (porism-html.xsl) would show
"§ 9" etc. Every reference to a § in the entry is an `xref` with the printed words as custom text. No reference
from another entry to this one is known to me.

## Conventions to add

- **Sätze numbered afresh in each §** (§ 2: Satz 1–4, § 4: Satz 1–3): theorem with the printed label as its title
  ("Satz 1"; for a named one the whole head, "Satz 2. Zeilenweise Konvergenz der beschränkten Bilinearformen"), as in
  Dehn's entry. PreTeXt then prints its own number as well.
- **Equation labels restarting in each § and with primes** ((2'), (5''), (7''')): hand-written `\tag{2'}` etc. on every
  display; a label printed once beside a braced or several-line system is a single `\tag` on the line it stands beside,
  or on an `aligned` block inside one `mrow` when the print braces the lines.
- **Run-in remark heads ("Erste Bemerkung.") with an italic statement**: `remark` with that title, the statement in `em`
  (PreTeXt sets remarks upright).
- **Letter-spaced words inside an italic statement** (Sperrsatz within italics, e.g. "einzelnen", "gleichmäßig",
  "beschränkte" in §§ 9–10): `em` inside the statement, which PreTeXt sets upright.
- **Problem labels Ia … IIIb** (§ 8): `definition` with the label and name as title; references are `xref` with the
  label as custom text.
- **Footnote on a division heading or a run-in theorem head**: hung on the first words of the statement / division,
  with a comment (§ 1 Schwarz, Konvergenzsatz; § 2 Satz 2; § 5 heading; § 6 "Definitionen").
- **Displays in footnotes**: inline `\displaystyle` math with a comment (the Bernstein precedent).

## What looks wrong in the original (all zoomed and kept as printed)

- PDF 300, Definition of the bilinear form: second row prints `a_{21} x_1 y_1` (600 dpi); the pattern gives `x_2 y_1`.
- PDF 301 (§ 2 (1)) and PDF 302 (the inequality after (2)): last root `\sqrt{\sum_{(q)} y_p^2}` — index p under a sum over (q) (600 dpi).
- PDF 320, Definition of the Spektrum: "Formenschar `A_2 - λA_2`" (600 dpi; both subscripts 2), where the sentence continues with `A_1 - λA_2`.
- PDF 321, footnote *: "Ähnlichkeitsproblemes (IIa)" — the text's similarity problem is IIIa (600 dpi). Left as plain text, not linked.
- PDF 320: "des letzteren. wird dies Problem" — full stop before a lower-case word.
- PDF 325, (2'''): the sum is printed `a_p x_p` without the primes of `x_p'''` that (2') and (2'') carry.
- PDF 326: the second partial sum prints `x_p' y_q'` (single primes, 600 dpi), where `x''` would be expected.
- PDF 326: "nach Satz III des § 2", though § 2 numbers its Sätze in Arabic figures; linked to Satz 3.
- PDF 327: "Wertsystemes `x_1', …, x_{m'}'`" (600 dpi), where n' is meant; (2') prints `x_p y_q` without primes; (4') prints `ξ_{n'} = c'x_n'` (subscript n); "die m' > n' ersten Veränderlichen `y_1, …, y_m`".
- PDF 328, (8'): `η_1 = y_1' = c'η_1'` (600 dpi), against `η_{m'} = η_{m'}' = c'y_m'` at the end of the same line.
- PDF 328: the form whose maximum is M' is printed `A_{n'}(x, y) = \sum_{p=1}^{n''}` (upper limit n'', 600 dpi); (9') has n'.
- PDF 329, (5''): second line's sum runs `p = n'+1` to ∞ over `y_p''^2`; the value systems "ξ, c'y''" with a single-primed c.
- PDF 294, footnote *: "S. 176—182)." with no opening bracket.
- PDF 331, footnote *: no full stop after "bezieht".
- PDF 332: "Matrizes" (sic).
- PDF 317: "dann und nur dann übereinstimmen, wenn sie denselben Rang haben" (where "äquivalent sind" would be expected) — words as printed.

## Faint marks kept at their sensible reading

- PDF 318, problem Ib: the sign in "`x_p = \sum w_{pα} ξ_α`" prints at 600 dpi as one thick bar; read as a worn `=`
  (the only reading that makes the phrase a transformation), with a comment.
- PDF 315, footnote **: a speck after "Veränderlichen," may be a closing quotation mark with no opening one; left out, with a comment.
- PDF 315, (2): its label prints "(2\" with a broken bracket; written (2).

## Judgments for a reviewer

- ≠ signs (PDF 312 `\sum_{(p ≠ q)}`, 314 `e_{pq} = 0 für p ≠ q`, 317–319 `|U| ≠ 0` etc.): the glyph looks like +, decided
  as ≠ from the mathematics (conventions.md).
- ν (PDF 301–303, `x_ν`, `ν = n + h`): integer index, so `\nu` (conventions.md).
- PDF 305: the indented, upright statement "Wenn ∑ a_pq x_p y_q beschränkt ist, …" with no heading is a theorem block
  (reviewers' rule), so PreTeXt prints it in italics with a heading the page does not have.
- PDF 306/316/331: the proofs headed "Beweis:" / "Beweis." are `proof`; arguments with no such word are plain paragraphs.
- PDF 316: the list of the four cases is an `ol` (marker "1."); "Fall 1. des Schemas am Ende von § 7" (PDF 319) links to its first item.
- PDF 331–334: Forderungen 1), 2) are list items inside the Vollständigkeitstheorem, 3) a paragraph inside the
  Symmetrietheorem; all references to them link there.
- PDF 310: the footnote on the heading of § 5 is hung on the first words of the Erste Bemerkung.
- PDF 305–306, 308, 321 and others: multi-paragraph footnotes run together into one `fn` (PreTeXt holds no `p` in `fn`);
  displays inside footnotes are inline `\displaystyle`.
- Short centred rules inside §§ 4, 8 and at the end (PDF 308, 309, 320, 334) are recorded in comments only.
- Exponents printed with a slashed ½ (PDF 310, `p^{½+η}`) are written `1/2`.
- PDF 310, "Anmerkung S. 304" links to the footnote on PDF 308 (hellinger-1910-fn-17).

## Not settled

Nothing is left unreadable.
