# Notes: brill-1910, A. Brill, "Über den Weierstraßschen Vorbereitungssatz."

Printed pages 538–549, PDF 542–553. The entry fills its pages alone: it begins on a fresh page
(PDF 542, below the running head) and ends on PDF 553 with a closing rule; Reye begins on PDF 554.

## What was done

- Pass 1: read the OCR (`./scan pagetext 542 553`) and every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked line by line against 300-dpi zooms; every formula
  read from zooms (500–600 dpi for the relation signs of (23), the end of (12), the
  inequality chain on PDF 546, display (32), and the inequality |a_mp| |x_0|^m |y_0|^{p−m} < g).
  The OCR's mathematics was ignored. OCR errors put right from the image include: "lüßt" → läßt,
  "laßt" → läßt (PDF 544), "swei" → *zwei* (italic, PDF 549), "nack" → nach (PDF 549),
  "von (8)" → von (3) (PDF 544), "Gleichung (5)" → Gleichung (8) (PDF 545), "positiven. Zahlen"
  → positiven Zahlen (PDF 546, a speck), and the junk lines "[set sideways on the page: …]"
  (PDF 547, 549, 551), which are the OCR's misreading of displays.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: 0, 8, 6, 7, 8, 5, 10, 7, 9, 9, 10, 2
  (PDF 542–553). The file has the same counts.

## Structure

- The opening paragraph (before "I.") is an `introduction`.
- Parts I., II., III. are `section`s with an empty title (see "Renumbered divisions").
- The articles 1.–9. run straight through the parts. They are `paragraphs` with the printed
  number as title ("1", …; PreTeXt adds the full stop), so the printed numbers stay as they are.
  The references "Art. 1", "Art. 5", "Art. 6", "Art. 7" are `xref`s with the printed words as
  custom text.
- The list "1. … 2. …" on PDF 545 is an `ol` with marker "1.".

## Equation numbering (reviewer, please check)

- (1)–(25) have `number="yes"`; they are the article's run.
- (4a) is labelled by hand (`\tag{4a}`), in a display of its own.
- (26) and (26a) are two lines of one display (PDF 551). A display with a hand label has no
  numbered lines, so (26) is labelled by hand as well. From that point the automatic run would
  be one behind the page, so (26)–(32) are all labelled by hand (`\tag{…}`). References to
  them are `xref text="custom"` with the printed label.
- Where the printed label sits between two lines of a display ((3), (4), (14), (18), (22),
  (23), (30), (32)), the number or tag is on the line next to it or just above it.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | Section 1 | brill-1910-i |
| II. | Section 2 | brill-1910-ii |
| III. | Section 3 | brill-1910-iii |

The two references to part I ("auf den in I abgehandelten", PDF 548; "des „Sonderfalles" (I)",
PDF 549) are `xref`s to brill-1910-i with custom text "I". The articles are not renumbered.

## Conventions to add

- The curled rho of this typeface (ϱ, PDF 546–553): `\varrho`, as Koebe has it.
- The curly phi (PDF 550–553): `\varphi`.
- Upright sans-serif capital F for the majorant polynomials 𝖥_i (PDF 545–546): `\mathsf{F}`
  (Koebe already uses `\mathsf{M}`).
- Fraktur capitals 𝔓, 𝔔 for power series: `\mathfrak{P}`, `\mathfrak{Q}`.
- "≡ … (mod x^{p+1})": `\equiv … \pmod{x^{p+1}}`.
- A prime printed after a subscript (ψ̄₀′, PDF 552): `\bar{\psi}_0{}'`. A prime printed above
  the subscript (f′_{k−1}): `f_{k-1}'`.
- Exponents printed as fractions (x^{1/σ} with a fraction bar): `x^{\frac{1}{\sigma}}`.
- The ordinal endings in formulas (k^ter, k^ten, p^te): `k^{\text{ter}}` etc.
- A row of dots spread across an aligned system (PDF 543, 551): an `mrow` of spaced `\cdot`.

## Kept as printed (they look wrong, or are odd, but the page prints them)

- PDF 543: "Setzt man α₁ in die dritte Gleichung (4), ein": the comma before "ein" is on the page.
- PDF 545: "ihrem absolutem Betrage" (sic).
- PDF 545: in the last display, β_{p−2}𝖥_{k+1} and 𝖥_{k+p−1} are in a lighter, smaller face
  than the first 𝖥_{k−1}. On PDF 546 the 𝖥_{k−1} of "𝖥_{k+1} − x²𝖥_{k−1}" is the same. I take
  them all as the same sans-serif F (the sense requires it) and say so in a comment.
- PDF 546: (13) is said to hold "wenn ϱ den Wert 4 überschreitet", but the next lines use
  ϱ ≧ 4, and (15) uses ϱ = 4. Kept.
- PDF 549, (23), and PDF 551, (26a): "y^{k−2} x 𝔔''(x)" and "x 𝔔^{(k)}(x)", with x and not
  x², x^k (compare (3)). Kept.
- PDF 551: the third equation of the system after (30) has no term ψ′χ′. Kept.
- PDF 552, (32): the second line ends with a full stop on the baseline, though the product goes
  on in the third line, and the χ of the third line carry no bars, unlike φ̄, ψ̄ and the final
  χ̄. Both kept, with a comment in the source.

## Faint marks (sensible reading kept, with a comment)

- PDF 544: the closing bar of |y_0| in |a_mp| |x_0|^m |y_0|^{p−m} < g is very faint; it is read
  as |y_0|^{p−m}, as in the next display.
- PDF 552: "endlichen" in the first line has broken letters ("endlic?en").

## Judgments

- (4a), F_k = y^k + xF_{k−1} (PDF 547, repeated without a number), F·α = … (PDF 547, (3)
  repeated without a number): transcribed as printed, without numbers.
- PDF 547: "wegen α_j < (1/4)^j·(j+1)," is set at the left margin as part of the sentence, not
  centred, so it is inline mathematics.
- The double sums on PDF 544 print their indices as superscripts only (Σ^p Σ^m); kept as
  `\sum^{p}\sum^{m}`.
- PDF 542 footnote: two paragraphs, joined into one `fn` (a fn holds no p).
- Titles in the citations: `pubtitle` for the journals and books (Abhdlgn. a. d.
  Funktionenlehre, Math. Werke, Math. Ann., Münch. Akad. Ber., Bull. de la Soc. math. de
  France, Monatsber. d. Berl. Akad., Abh. a. d. Funktionenlehre, Werke, Theor. d. analyt.
  Funktionen, Münchener Akad. Ber., Münch. Ber., and the dissertation title "Der Eisensteinsche
  Satz", which is in printed quotation marks and so also in `q`); `articletitle` for "Zur
  Funktionenlehre".
- No references to other entries of the volume.

Nothing is unreadable.
