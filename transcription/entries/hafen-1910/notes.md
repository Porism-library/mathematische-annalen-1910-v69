# Notes: hafen-1910

M. Hafen, *Studien über einige Probleme der Potentialtheorie.*, printed pp. 517–537, PDF 521–541.

## What was done

- Pass 1: I read all 21 page images beside the OCR (`./scan pagetext 521 541`) and wrote `manifest.md`.
- Pass 2: I wrote the whole entry in `source/entries/hafen-1910.ptx`, from the heading on PDF 521 to the closing rule on PDF 541. The prose comes from the OCR, checked against the images. Every formula was read from zooms (300 dpi, 600–1000 dpi for doubtful marks). There is a page comment at every printed page 517–537.
- I cropped Figs. 1–3 to `assets/hafen-1910-figure-1..3` and wrote a `description` for each. Figs. 1 and 2 sit side by side in a `sidebyside`, as printed.
- Pass 3: `./scan validate` is clean, and every reference has a target. I did not build HTML or PDF.
- Display count: on every page, the displays in the file match the displays on the scan. Where the original sets two neighbouring displays (for example (5) and (6) on PDF 523, or (8) and (9)), I joined them into one `md` with one `mrow` per line. The lines and labels are unchanged.
- Counts: 5 sections, 50 labelled equations (§1: 10, §2: 16, §3: 13, §4: 9, §5: 2), 3 condition lists, 3 figures, 4 footnotes.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 529 (§ 2, example): the abbreviations set both radicals equal to `ϱ₁`: `√(r²+(z−h)²) = ϱ₁`, `√(r²+(z+h)²) = ϱ₁`. The second should be ϱ₂ (ϱ₂ is used straight after). Checked at 600 dpi.
- PDF 536 (§ 4, display after "einsetzt, so ergibt sich"): the second line has `F''(ξη)`, where the first line, (4) and (5) all have `F'`. Compared at 1000 dpi with the F′ of the line above: two strokes against one.
- PDF 537 (§ 4, "Setzt man nun noch xη statt η"): the first integral reads `∫₀¹ dx/√(1−ξ)`, with "dx" (dξ expected). Checked at 600 dpi.
- PDF 538: "multiplizert" (for "multipliziert").
- PDF 539 (§ 4 example): the denominator under the Ψ-integral has `− 8x`, while the next display has `− 8ax`. Also `u₁ = s_a` against `u₂ = ½ s_{2a}`. Both kept.

## Judgments for the reviewer

- PDF 525, § 2: the relation in "wenn ξ² ⋛ a² ist" is printed as two short strokes over a `<`, i.e. `>` over `<` (zoom at 600 dpi). I wrote `\gtrless` (≷). It could be some other stacked sign, but ≷ fits the shape and the sense (ξ² ≠ a²).
- PDF 529–533 (§ 3) and PDF 540–541 (§ 5): the prescribed boundary functions in § 3, and the constant and given function in § 5, are printed in an upright sans-serif type (𝖥₁, 𝖥₂, 𝖠, 𝖥). In § 3 this is a real difference: in (4) and (5), `𝖥₁(r) = F₁(r) + …` sets the upright 𝖥₁ against the italic F₁. So I wrote `\mathsf{F}_1`, `\mathsf{F}_2`, `\mathsf{A}`, `\mathsf{F}` everywhere these letters are upright, and kept italic F elsewhere.
- PDF 524 (§ 1, "Nun ist"): `cos(λ'ηξ₁)` has a speck after λ that looks like a prime. A prime makes no sense there, so I read it as a blemish and wrote `\cos(\lambda\eta\xi_1)`, with a comment.
- PDF 529 (§ 3, condition II) and PDF 533 (first display): there is a blank space where a `+` would stand (`z =   h`, `f₁(ξ) =   1 − …`), against `z = −h` and `± 1` in the line below. No sign is printed, so I wrote none. Each place has a comment.
- PDF 533: the prime of `f'(ξ)` in the density formula is faint. I read f′, as in § 2 (13), which the formula copies.
- Radicals: most are printed short (no overline). In every case I wrote the radicand the mathematics needs, which matches the places printed with an overline. The one case worth checking: PDF 539, the denominator radical is printed before the "4" only. I wrote it over the whole denominator, as the next display requires, and left a comment.
- PDF 533, footnote *): its mark stands at the end of display (12), and a `fn` cannot go inside `md`. I hung it right after the display.
- "tang" and "arctang" are written as `\operatorname{tang}` and `\operatorname{arctang}`. ρ is written `\varrho`, since the face prints the curled form.
- § 3 condition II and IV a)/b) are printed over two lines; I joined each into one list item.
- The condition lines for Ψ(ξ) in § 4 (PDF 534) are set in a narrow column beside Fig. 3, without labels. I kept them as running text after the display of ΔΨ, with `\log \frac{2\sqrt[4]{x^2+y^2}}{\sqrt{\xi}}` inline, since it sits in that run of text.
- The "Beispiel(e)" leads (PDF 523, 528, 538) are letterspaced, so I set them in `<em>`.
- The OCR's "Paregraphen" (PDF 540) is "Paragraphen" on the image.
- The OCR read the label of the last display on PDF 537 as "(9)". The image prints "(8)" (checked on a zoom), and (9) follows on PDF 538.

## References

- All of them are inside this entry. "§ 1 (8)" and the like are written as one `xref` to the equation with `text="custom"`. "§ 2" on its own is an `xref` to `hafen-1910-s2`, and "Bedingungen I bis III" uses `xref`s to the list items.
- Fig. references ("Figur 1", "Figur 2") are `xref`s to the figures.

## Renumbered divisions

None: § 1–§ 5 become sections 1–5.

## Conventions to add

- `\gtrless` for the stacked >/< sign (PDF 525).
- An upright sans-serif capital that stands for a different quantity from its italic namesake is written `\mathsf{…}` (𝖥₁ against F₁ in hafen-1910 § 3, PDF 531).
- The ditto mark „ in case displays is written `\text{„}`.
- "tang"/"arctang" are written `\operatorname{tang}`/`\operatorname{arctang}`.
