# Notes: haar-1910

Haar, "Zur Theorie der orthogonalen Funktionensysteme. (Erste Mitteilung.)", printed
pp. 331–371, PDF 335–375. File: `source/entries/haar-1910.ptx`. Figures:
`assets/haar-1910-figure-1` … `-4` (cropped, not redrawn).

## What was done

- Pass 1: read every page from the page image beside the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed page by page from 300-dpi zooms (600 dpi for every doubtful glyph);
  prose checked against the image, all mathematics read from the image. Page comments
  `<!-- page N (PDF M) -->` at every page start. The whole entry is there, from the title on
  PDF 335 to the closing rule on PDF 375.
- Pass 3: `./scan validate` is clean ("references: every one has its target").
- No macros were added to `main.ptx`.
- Display counts were checked page by page while writing; every formula on a line of its
  own is an `md`.

## Structure

- Inhalt and Einleitung sit in the chapter's `introduction`. An introduction takes no titled
  `paragraphs`, so both centred headings ("Inhalt.", "Einleitung.") are paragraphs of their
  own, as koebe-1910 does with its "Inhaltsverzeichnis.". The table of contents is a nested
  `ul marker=""` with xrefs and the printed page numbers.
- Kapitel I–III → sections; §§ (restarting in each Kapitel) → subsections.
- The title footnote *) (PDF 335) hangs on the first words of the Einleitung ("In der").
- The footnote **) on the heading of Kap. I § 2 (PDF 343) hangs on the first word of the § ("Der").
- Footnotes holding displayed formulas (PDF 340–341, 343) have those formulas as inline
  `\displaystyle` `m`, since `fn` takes no `md`; each one is marked with a comment.
- Footnote **) on PDF 346 is printed inside the display "0 < δ < a < π/2 − δ**)." The
  `fn` follows the display, and the full stop has been moved into the mrow.
- Statements set in italics without a heading are `theorem` (one `lemma`: the Hilfssatz,
  PDF 354), following the standing rule. Several of them are run into a sentence after "den
  folgenden Satz:" or "das Resultat:", so the paragraph is split at the colon. In two of
  them (PDF 339–340 and 364) the opening words are upright on the page and the italics start
  mid-sentence. The block holds the whole sentence, with a comment saying so. Italic
  conclusions that run into a sentence ("so sagen wir, daß …", "d. h. die …") were left as
  `em` inside the paragraph.
- The labels A) and B) of the Hilfssatz are paragraphs with ids (haar-1910-annahme-a/-b).
  Every later "Annahme A)" / "B)" is an xref to them.
- Page references "S. 335, 336, 340, 341, 344, 350, 355, 356, 362" are xrefs with
  `text="custom"` to the element on that page: haar-1910-p335, haar-1910-kriterium,
  haar-1910-p340, haar-1910-p341, haar-1910-p344, haar-1910-hilfssatz,
  haar-1910-satz-kosinus, eq-11, haar-1910-p362.
- External reference: Faber's 1910 note in the Jahresbericht der DMV (fn-22, PDF 372) is not
  in this book. The comment says so. (faber-1910 in this volume is another paper.)

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Kapitel I | section 1 | haar-1910-kap-1 |
| Kapitel II | section 2 | haar-1910-kap-2 |
| Kapitel III | section 3 | haar-1910-kap-3 |
| Kap. I, § 1 / § 2 / § 3 | 1.1 / 1.2 / 1.3 | haar-1910-kap-1-art-1 / -2 / -3 |
| Kap. II, § 1 … § 4 | 2.1 … 2.4 | haar-1910-kap-2-art-1 … -4 |
| Kap. III, § 1 … § 4 | 3.1 … 3.4 | haar-1910-kap-3-art-1 … -4 |

All references to them inside the entry are xrefs.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 336: "Sysem" for "System".
- PDF 341: second line of the display: "(v_{ν_p}(t) − f_{ν_p}(t) dt|" has no closing parenthesis.
- PDF 341: the footnote ends "… alle gestellten Forderungen erfüllt" with no full stop.
- PDF 343: "|f_{ν^{(q)}}(a)]_{ν^{(q)}}| > …" has no opening bracket "[".
- PDF 343: the last term of the long inequality is "G^{q−1}", where the rest of the line has G^{(q−1)}.
- PDF 344: (4') prints "Qu" where v is meant. A reader has pencilled a v over it.
- PDF 346: "ω_n = ∫_0^β |Σ cos pt cos pa| dt": the upper limit is β (600 dpi), where the interval is [0, π].
- PDF 347: "∫ |sin(2n+1)ϑ / sin ϑ| dt > …": "dt" in an integral over ϑ.
- PDF 348: the transformation "z = ∫_α^x (p(x))^{−1/4} dx" and both integrals in the footnote have exponent −1/4. The substitution two displays earlier has −1/2 (600 dpi).
- PDF 350: "Zweke" for "Zwecke". Also "a_n(θ)" (italic a) in the text, against "α_n(θ)" in the formula just above (600 dpi).
- PDF 355: "Zuordnnng" (600 dpi).
- PDF 355: "f_p(s) = [f(a)]_p = …", with the s on the left (that is the author's notation).
- PDF 356: "Funktionenmemge" (600 dpi).
- PDF 360: "Σ v_n(z) ∫_0^π f(z) v_n(z) dt" (z in the integrand, dt). Also "[f_n^*(z)]_n" with a subscript n on f^*.
- PDF 361: the formula for K_n^*(z, t) has no factor 2/π in front of the cosine sums.
- PDF 360 (a broken glyph, not a misprint): the 2 in the summation range "n = 1, 2, ⋯" is broken and looks like a z. It is read as 2.
- PDF 369: in the drawing of K_2^(1)(s, t), the upper right quarter prints 0, where 2 is meant. A reader has pencilled a 2 over it. The description says so.
- PDF 371: "[f(a, t)]_n^{(p)} = …" (a, t) in the first display.
- PDF 373: "χ̄_2^{(1)}(0)" for χ̄_2^{(1)}(s) (600 dpi).
- PDF 374: last term "χ̄_n^{(p)}(s) χ_n^{p)}(t)", with no bar and no opening parenthesis on the second factor (600 dpi).
- PDF 375: "könnten wie dadurch erhalten" ("wie" for "wir").
- PDF 359: footnote *) ("Bei Zugrundelegung der Randbedingungen (5) bezw. (5') …") has no mark in the text. It is attached after "… wenn f(z) eine beliebige stetige Funktion ist.", where its remark belongs. A reviewer should confirm the placement.

## Judgments a reviewer should check

- PDF 346 footnote **): "das Integral ω_ν". The subscript looks like ν (or v), not n. It is kept as ν.
- PDF 362: in the large display the small exponents of sin are read as 2 (sin²). The printed 2 and 3 look alike at this size, and the Fejér kernel needs 2.
- PDF 366, 370: the superscript in χ_ν^{(κ)} and the index of q_κ are read as Greek κ (the partner of k, as ν is of n). The glyph could be an italic x. Please check.
- PDF 371: "l̄_n^{(p)} = 1/2^{n−2} oder = 1/2^{n−1}": the first exponent is read as n−2 at 600 dpi.
- PDF 373, 374: in α_2^{(1)} (PDF 373) and the second α_2^{(2)} (PDF 374) a reader's pencil mark covers the subscript. Both are read as 2, matching the rest of the passage. If the print has 1 under the pencil on PDF 373, that is a misprint.
- PDF 344 (4'), 366, 369, 373, 374: reader's pencil marks (a "v", an "= 0" after a display on PDF 366, a "2" in a diagram, marks on subscripts) are not transcribed. Comments mark each one.
- PDF 352: a short vertical stroke before Σ ("Reihe|Σ …"), with no partner, is taken as a printing mark and not transcribed. The short centred rule after the proof on PDF 352 and the closing rule on PDF 375 are recorded in comments.
- PDF 338: the second e of "orthogonalen" is broken. PDF 343: "Séries" is damaged. Both are transcribed at their sensible reading, with comments.
- PDF 343 footnote: "3e série" is printed with a superior e. PreTeXt has no superscript in text.
- The case displays on PDF 340 and 365 use ditto marks („) under "wenn"/"für", written `\text{„}`. Please check that this glyph comes through in the PDF build.
- Figures 2 and 3 (PDF 369) are crops of two panels each, with empty captions as in the original. Figure 3 keeps its printed panel labels K_2^(1)(s,t), K_2^(2)(s,t) inside the crop. Figures 1 and 4 have their printed labels (K_1(s,t), q_κ) as captions, cropped out of the image. PreTeXt numbers all four figures. The original numbers none.
- v/ν: decided from the mathematics, as conventions.md says: v_{ν_p} (the function v for "Vorzeichen", the index ν), ν', ν'', ν^{(q)}, and ν in "wobei ν die kleinste ganze Zahl" (PDF 347). v_n(z) is the Sturm–Liouville function.
- θ and ϑ: the approximation formula on PDF 350 prints θ (closed theta). Everywhere else the page has ϑ. Both are kept, as `\theta` and `\vartheta`.

## Conventions to add

- Ditto marks in case-by-case displays: `\text{„}`.
- A limit printed as a roman L with the limit underneath: `\mathop{L}\limits_{…}`.
- Unheaded centred headings in an introduction (Inhalt., Einleitung.) are plain paragraphs, as koebe-1910 already does.
