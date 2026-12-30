# Transcription conventions: Mathematische Annalen, Volume 69

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/mathematische-annalen-1910-v69-glyphs.png`.

## Glyphs

- **a / α**: Italic a is a single-storey slanted letter with a small tail at the lower right, sitting on the line like the text; α is rounder and wider, an open loop whose right side crosses into two short tails, and is set slightly upright. In Rosenthal both appear as case labels: 'a)' roman, 'α)' Greek, and 'Geraden a' italic. Write: `a, \alpha`. (see PDF 227)
- **x / χ**: Italic x is a small letter of two crossing curved strokes sitting on the baseline; χ is taller, with its long stroke descending well below the baseline (Haar's system χ, χ₁(s), χ₂⁽¹⁾(s)). Write: `x, \chi`. (see PDF 365, 458)
- **≦ / < (≧ / >)**: The book's 'less than or equal' is a < with TWO bars beneath it (≦), clearly taller than the plain < beside it; write \leqq and \geqq. A single-bar ≤ was not seen; if one does occur, write \leq and note it. Write: `\leqq, <, \geqq, >`. (see PDF 297, 365)
- **𝔐 / M**: Riesz writes sets with the Fraktur capital 𝔐 (broken black-letter strokes), but in places also an italic M for a measurable set (PDF 458, 'meßbaren Menge M'); transcribe each as printed: \mathfrak{M} for the black-letter form, M for the italic. Write: `\mathfrak{M}, M`. (see PDF 458)
- **≠ / +**: The book's not-equal sign is a crossed sign that at this resolution looks almost exactly like a plus sign (the text layer also reads +), e.g. Riesz PDF 499 'für welche, wenn a ≠ c, ∫_a^c |ξ(x)|² dx = 0', where only ≠ makes sense. Decide each case from the mathematics: write ≠ (see latex) where a relation is meant, + where a sum is meant; note any case the context does not decide. Write: `\neq, +`. (see PDF 499)
- **v / ν**: Not settled. At 150 dpi the index letter in 'ν = 1, 2, ⋯, k' and a_{νi} (Bilimowitsch) looks the same as the italic v of Jacobi's coordinates 'r, v, i' on the next page: both rounded with a curl at the upper right. Context suggests ν for indices and v for the coordinate, but the shapes do not decide it. A reviewer should decide, perhaps from a higher-resolution scan. Write: `v, \nu`. (see PDF 590, 592) **Settled (Koebe review):** even at 300 dpi the two shapes are the same in this typeface (Koebe PDF 13 'wenn ν die Ordnungszahl' against PDF 22 'e^{uπi/ω} = v, … v-Ebene'), so decide from the mathematics, as with ≠/+: write \nu for integer indices, orders, exponents and signature numbers (ν = 1, 2, ⋯; ν_1, …, ν_q; lim_{ν=∞}); write v for a variable, coordinate or new complex quantity (the v-Ebene, Jacobi's r, v, i). Do not flag these any more. Flag only an occurrence the context really does not decide.

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
