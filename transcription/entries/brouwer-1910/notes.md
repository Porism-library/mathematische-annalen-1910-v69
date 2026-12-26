# Notes: brouwer-1910, "Beweis des Jordanschen Kurvensatzes." (PDF 173–179)

## What was done

- Pass 1: I read all seven pages and wrote the manifest. The prose comes from `./scan pagetext`, checked
  line by line against zooms at 300 dpi. The letters in question were read at 600 dpi.
- Pass 2: I wrote the whole entry in `source/entries/brouwer-1910.ptx`: an introduction, §§ 1–6 as
  sections with empty titles, Theorems 1–6, the Hilfssatz, Sätze 1, 1a, 2, 3, two footnotes,
  five figures (cropped, not redrawn) and page comments for pages 169–175.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- There are no displayed formulas in this article; I counted 0 on each page.

## OCR errors corrected (read on the image)

Here are the OCR's misreadings that I corrected from the image: nieht → nicht, Grense → Grenze, abzühlbar → abzählbar, Konlinuums →
Kontinuums, besitst → besitzt, s0 → so, süzt → sitzt, susammenhängenden → zusammenhängenden,
stündlich → ständlich, lüßt → läßt, würe → wäre, Zuwischengebiete → Zwischengebiete,
Tinaum → tinuum, gansen → ganzen, "S. 88" → "S. 83" (footnote **, PDF 173), and "zu G₁" →
"zu G₂" (PDF 177, "welche sowohl zu G₂, wie zur Restmenge von G₂"). All the mathematics was
read from the image.

## Judgments for a reviewer

- **Numbering of the Sätze (PDF 178–179).** The article has two runs: Theorem 1–6, then an
  unnumbered Hilfssatz, then Satz 1, 1a, 2, 3. PreTeXt has one counter for all of them, so Theorem
  1–6 come out as 1–6, the Hilfssatz (`lemma`) as 7, and the Sätze as 8–11. I gave each Satz its
  printed label as its `title` ("Satz 1", "Satz 1a", ...), so it prints as something like "Satz 8
  (Satz 1)". The porism XSL only maps Roman-numeral titles onto the number, not "1a". A reviewer may
  prefer another scheme.
- **Cross-references** to the theorems, the Hilfssatz, the Sätze and the §§ are `xref`s with
  `text="custom"` that keep the printed words ("Theorem 2", "Hilfssatzes", "§ 3"). That way the
  German name PreTeXt gives a theorem ("Satz") does not replace "Theorem".
- **Weg 𝔉 (PDF 176, line 6 of the text; also in Fig. 2).** The letter is a curly capital F with a hooked
  top. I read it as Fraktur and wrote `\mathfrak{F}`, by comparison with the Fraktur 𝔊 of Theorem 3
  (PDF 174). It could be a script F (`\mathcal{F}`); please check.
- **τ (PDF 176 "Teilstreckenzuge τ"; PDF 178–179 "Menge τ", τ′, τ″).** At 600 dpi the glyph is a bar
  with a hooked stem, which I read as Greek tau. Fraktur 𝔯 is the other possibility.
- **Left subscripts r, l (PDF 175–176).** The regions are printed as γ with a small r or l at its
  lower left. I wrote `{}_r\gamma`, `{}_l\gamma`, `{}_r\gamma_2`, `{}_r\gamma_3`, and so on.
- **C′ₐ, Cₐ (PDF 177).** At 600 dpi the subscript is a single-storey italic a, not α (see the
  conventions' a/α rule), so I wrote `C'_a`, `C_a`.
- **z′, z″ (PDF 178–179).** This is italic z with this typeface's descending tail (compare the italic "zwei"
  on PDF 173), not a script letter.
- **"e < ½a" (PDF 174).** The letter is italic e, not ε.
- **Footnote *) (PDF 173).** "2me éd." has "me" printed as a superscript. PreTeXt has no superscript in
  text, so I wrote "2me", with a comment.
- **Specks, kept out:** a speck after "den" in "den Jordanschen Satz" (PDF 173, last line of
  the introduction; the OCR reads it as an apostrophe), and a dot above w₁ in "Wege w₁ und w₂"
  (PDF 175, second-to-last paragraph). Neither is a printed character. I left comments at both places.
- **Theorem 1 (PDF 174)** has no "Beweis."; the sentence after it ("Im entgegengesetzten
  Falle …") is a plain paragraph, not a `proof`. Theorems 2 and 3 print "Beweis." and have `proof`s.
- **Italic runs:** "*und* K₂ *innerhalb g verbindet*" (PDF 175). The emphasis starts at "und", and
  K₁ before it is ordinary math. Also the italic sentences "Mithin liegen sowohl in γ₁ wie in γ₂
  Punkte von c₂′." (PDF 177) and "und γ₂ keinen Punkt von c₂′ enthalten kann" (PDF 178).
- **Figures** are crops that include their printed "Fig. N." labels; the captions are empty, as in
  other entries. Their widths are about the printed size relative to the text block.

## Looks wrong in the original

Nothing found. The proof of Theorem 2 removes squares free of K₁ and finds K₂ in the regions γ.
That is as printed and consistent.

## Renumbered divisions

None: §§ 1–6 become sections 1–6.

## Conventions to add

- In this article, "Theorem n" and "Satz n" are separate printed runs within one article. The printed label of
  the second run goes in the block's `title`, and references keep the printed words as custom
  `xref` text. Reviewers may want one rule for the book.
- Left subscripts (r, l before a letter): `{}_r\gamma`.
