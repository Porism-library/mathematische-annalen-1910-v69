# Notes: brouwer-1910-4

Brouwer, *Die Theorie der endlichen kontinuierlichen Gruppen, unabhängig von den Axiomen von
Lie. (Zweite Mitteilung.)*, printed pp. 181–203, PDF 185–207. The whole article, from its title
at the top of PDF 185 to the end of its text on PDF 207.

## What was done

- Read every page against the OCR (`./scan pagetext`) and zooms of every paragraph, and zoomed
  every formula of PDF 188–192 at 450–600 dpi. Prose from the OCR corrected on the image;
  mathematics from the image only.
- Eight sections (§ 1–§ 8) with printed titles (final full stops dropped); page comments at every
  printed page; 12 footnotes; display (1) numbered; two italic, headless "Sätze" (PDF 197, 207)
  marked up as `theorem`s (PreTeXt adds a heading the original does not have).
- Added the macro `\twoix` to `source/main.ptx` (see below).
- `./scan validate`: clean; every reference has a target.
- Display count per page checked against the file: PDF 188: 1, 189: 4, 190: 2, 191: 8, 194: 1,
  198: 1, 203: 1 (18 in all).

## Notation choices a reviewer should check

- **Two rows of indices (PDF 190–192).** In the part of § 2 about a rectangle, the points B and
  the sets Y, Z have two indices on each side, one at the ordinary subscript height and one set
  beneath it (e.g. the four corners ₁₁B ₁₂B ₂₁B ₂₂B, PDF 190). Written as left and right subscripts
  of `\substack`s through the new macro `\twoix{first}{second}`. When the first row is empty
  (₁₁B_{·1}, PDF 190, and Z_{·p} in the display on PDF 190) the macro keeps an empty row. When a
  letter has only a single right index (₁₁Z_q), the index is an ordinary subscript.
- **The group ν (PDF 187–188)** is the Greek ν by its shape (a point at the bottom and a hook at
  the top right, PDF 187), unlike the italic v of the coordinate P(u, v) on the same page.
- **v on PDF 192–193** ("Teilmenge v", "Die Menge v", "v_W"): shaped like the italic v of P(u, v),
  not like the ν of PDF 187. Written `v`. Brouwer names these sets with Greek letters (ν, ϱ, ϑ),
  so it could be an upsilon υ. **Reviewer: please decide.**
- **The light f (PDF 188–190, 206).** The index f in ₁B_f, ₁Z_f, ₁Y_{pf} etc. (PDF 188–190) and
  the "Gebietsmenge f" on PDF 206 (three times) use a lighter glyph of another shape (thin, with a
  long descender and a crossbar, like ƒ). The bold italic f of f(ε₀) (PDF 189), f/2ⁿ (PDF 200–201)
  and the "Fundamentalreihe f" (PDF 204) is different. All are written `f`. It might be a Fraktur
  𝔣 or a script letter. **Reviewer: please decide whether to set it apart.**
- **P_{h_τ} (PDF 195, three times):** the index of h is tiny; read as τ, possibly r.
- **g_l (PDF 206):** the index of "Grenzmengen g_l" is tiny; read as l, possibly i.
- **{}_{11}Z_q (PDF 190, last line, "in ₁₁Z_q überführen"):** the OCR read the right index as 2;
  at 600 dpi it has the shape of the q's around it. Written q.
- **The upright Q₁ (PDF 195, "und erst dann Q₁ festhalten")** is set upright there and italic
  everywhere else; written as the same `Q_1` (typography only).
- **(h) and h (PDF 189, 191):** the superscripts ₁Z^{(h)}_{p+1} and Z^h, Z^{(h)}, B^{(h)} are h (an
  ascender, no k-arm) at 600 dpi.
- **Spaced run-in words** "Erster Fall." (PDF 205) and "Zweiter Fall." (PDF 207) are letterspaced in
  the original; kept as plain words, with a comment.
- **Extra vertical space with no heading** before some paragraphs (PDF 188, 189, 192 (twice), 197,
  201, 203, 205, 207): kept as ordinary paragraph breaks, each with a comment.
- **Footnote on PDF 196** is printed in two paragraphs; joined into one, since `fn` holds no `p`
  (recorded in a comment).
- **References to brouwer-1910-2:** the footnote on PDF 197 cites its first page (S. 176) and is an
  `xref` to the entry; the footnotes on PDF 203 cite S. 178 and S. 179 and carry `XREF` comments
  (brouwer-1910-2, page 178 (PDF 182) / page 179 (PDF 183)).
- **References to the first Mitteilung** (§§ 2, 3, 4 of Math. Ann. 67) are outside this book:
  printed words with `<!-- XREF: Math. Ann. Bd. 67 (Erste Mitteilung), § n, not in this book -->`.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 187: "entprechende" (for "entsprechende").
- PDF 188: "Seien nämlich nämlich" (the word printed twice).
- PDF 201: "in einer Entfernung < ε₁" where ε is the quantity defined just before (T₁ < ε).
- PDF 202: "Uutergruppe" (turned n).
- PDF 203: "zeigt man an genau derselben Weise" ("an" for "in").
- PDF 205: "wenn z₁ > h − ε₁" (kept as printed; the sense might want another sign; not judged).

## Faint marks, kept at their sensible reading (no question for a person)

- PDF 189: a speck after ϑ ("Teilmenge ϑ von ϱ").
- PDF 196: broken p in "Gruppe" and broken r in "Periode" (footnote).
- PDF 197: a speck after the prime of c' ("c und c'").
- PDF 199: a blurred mark after ϰ in "Kurven ϰ' und π'", read as a prime.
- PDF 201: a dot after T in "Transformationen (a/2ⁿ)T·(a und n …)", a speck.

## Renumbered divisions

None: § 1–§ 8 are sections 1–8.

## Conventions to add

- Two rows of indices (one at subscript height, one beneath): `\twoix{first}{second}`, a
  `\substack` with a `\vphantom` row so that an empty first place keeps its row.
- ϰ (the curly kappa of the curves ϰ') is `\varkappa`; ϱ `\varrho`; ϑ `\vartheta`; φ `\varphi`;
  ε `\varepsilon`, as the glyphs are printed in Brouwer.
- The order type *ω + ω is `{}^{*}\omega + \omega`, as in brouwer-1910-2.
