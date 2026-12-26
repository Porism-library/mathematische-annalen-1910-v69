# Notes: salkowski-1910

E. Salkowski, *Beiträge zur Kenntnis der Bertrandschen Kurven.*, printed pp. 560–579, PDF 564–583.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images (zooms of every footnote, every
  formula and doubtful word, in `zoom/`); all mathematics read from the zooms (300 dpi, 600 dpi
  where needed). Page comments at each printed page. The opening (before section I) is an
  `introduction`.
- Six figures cropped: Fig. 1 `crop 565 205 341 140 150`, Fig. 2 `crop 566 78 387 102 108`,
  Fig. 3 `crop 573 211 288 132 121`, Fig. 4 `crop 581 160 125 170 170`, Fig. 5
  `crop 582 77 132 136 122`, Fig. 6 `crop 583 243 148 108 125`. Each crop was checked for clipped
  labels and stray text. Captions are empty (the original prints only "Fig. N."), and each
  figure has a description.
- Display count checked page by page against the scan: 3, 5, 9, 6, 5, 4, 10, 1, 3, 9, 3, 2, 11,
  5, 1, 1, 5, 5 on PDF 566–583 (none on 564–565). The file has the same counts.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | section 1 | `salkowski-1910-s1` |
| II. | section 2 | `salkowski-1910-s2` |
| III. | section 3 | `salkowski-1910-s3` |
| IV. | section 4 | `salkowski-1910-s4` |
| V. | section 5 | `salkowski-1910-s5` |

The text cites these only in words ("im ersten Abschnitt", "im nächsten Abschnitt"), never by
numeral, so no reference needed to be redirected.

## Conventions to add

- **Parallel-and-equal sign** (printed like #, PDF 566, 583): `\mathrel{\#}`.
- **Trigonometric abbreviations** tg, ctg: `\operatorname{tg}`, `\operatorname{ctg}` (I did not add
  macros, because a parallel job might define the same names).
- **Angle sign ∢** (PDF 567): `\sphericalangle`.
- **ϰ, ϑ, ϱ** written `\varkappa`, `\vartheta`, `\varrho`, as other entries in the book already do.
- **Degree** printed as a superscript 0 ("90⁰", PDF 566): `90^{\circ}`.

## Judgments for the reviewer

- PDF 567 (I (2)): the equation number is (2), with (I) and (II) after it, then section II
  restarts at (1). So all labels are written with `\tag`, and the ids carry the section
  (`eq-s1-…`, `eq-s2-…`, `eq-s4-…`).
- PDF 571: "n ≠ ½" is printed with a sign that looks like +. It is read as `\neq` under the
  book's ≠/+ convention, because the next words are "für n = ½".
- PDF 574: in "Die Kurve (O) ≡ (ξ, η, ζ)" the sign is heavy and its bars run together. I read it
  as `\equiv`, like the clear ≡ in "(P) ≡ (x, y, z)" (568) and "S ≡ (ξ, η, ζ)" (567). It could be
  a plain =.
- Statements set as theorems: indented roman paragraphs (565, 570) and italic paragraphs (566,
  569, 582, 583). Italic sentences run into the end of a paragraph (574 twice, 578, 581) are
  `<em>`, not blocks. The roman paragraph on PDF 573 that restates the kinematic generation
  ("Die Ebene einer schiefen Astroide …") is left as a plain paragraph.
- PDF 579 "(S. 572)" is an `xref` to the hyperboloid display on printed p. 572 (PDF 576),
  `salkowski-1910-hyperboloid`.
- Footnote 1 (PDF 564): "Besondere transzendente Kurven" is Scheffers' article in the
  Encyklopädie, printed roman with no quotation marks. It is left as plain text and not made an
  `articletitle`, which would add quotation marks. Article titles in the other footnotes are
  likewise plain; journal and book titles are `pubtitle`.
- Variable v (the helix parameter) is written v, not ν, under the conventions' settled rule
  (it is a variable).

## Faint or broken marks (kept at the sensible reading)

- PDF 566: the A of "Astroide" ("wird die Astroide rechtwinklig") is broken.
- PDF 571 (8a): the v in "cos(2v − α)" of the x line is damaged; read v, as in the y line.
- PDF 574: the first O of "Höhe OO'" (line 2) is damaged.
- PDF 580: the r of "Halten wir" is broken ("wi'").
- PDF 570: a stray dot to the left of the brace of (8); it is not transcribed.

## What looks wrong in the original (kept as printed)

- PDF 570 (8): the second fraction of the x line has the denominator 4(1 − 2n); the y line has
  4(1 + 2n). Zoom confirmed.
- PDF 572: "die Form von ϱ" has no subscript, although the curve's radius just computed is ϱ₁.
- PDF 575: the radii of (O) are printed with ds (ϱ̃ = ds/dw̄, r̃ = ds/dw̄'), although the curve's
  arc is σ.
- PDF 575: ∂²X/∂s² = ϰa'' − (ϰa + τ)(sin α / l) u, printed with "(ϰa + τ)".
- PDF 579: the third natural equation is printed 1/τ = ds/dw' (= a radius).
- PDF 581: "welche diesmal der zugeordneten Kurve (P) nicht kongruent" — (Q) seems meant.
- PDF 573: "d. h. der Kurve der (R)" (line break between "Kurve" and "der").
- PDF 583: no comma after "mit der Spitze C" before "so gehen".

## Unreadable

Nothing.
