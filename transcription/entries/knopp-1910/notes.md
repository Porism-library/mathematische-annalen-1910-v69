# Notes: knopp-1910, Nichtfortsetzbare Dirichletsche Reihen (PDF 288-292, printed 284-288)

## What was done

- Pass 1: read all five page images with `./scan pagetext 288 292` beside them; manifest in
  `manifest.md`. The entry fills PDF 288 from the top (Koch ends on PDF 287) and ends on
  PDF 292 with the date line and footnote, before the closing ornament.
- Pass 2: prose from the OCR checked line by line against the page images; every display
  read from 300-dpi zooms, relation signs and doubtful subscripts at 500-600 dpi
  (zooms in `zoom/`). Written to `source/entries/knopp-1910.ptx`.
- Pass 3: `./scan validate`: clean, every reference has its target.

## Counts

- Displays per page, scan / file: PDF 288: 4/4; 289: 6/6; 290: 5/5 (two inside the second
  Satz) plus 1 in the footnote, written as a `\displaystyle` `m` because `fn` holds no `md`
  (as Haar's entry does); 291: 7/7; 292: 1/1.
- Numbered equations (1)-(9), `number="yes"`, ids `knopp-1910-eq-1` ... `-eq-9`; the repeated
  label (1) on PDF 290 is `\tag{1}` on `knopp-1910-eq-1-again`. References to (1) after that
  point to the first (1) (same series).
- Two unnumbered Sätze as `theorem` (`knopp-1910-satz-1`, `-satz-2`), each with its
  "Beweis." as `proof`. Three footnotes (`knopp-1910-fn-1` .. `-fn-3`).
- No figures, no divisions, no macros added.

## Looks wrong in the original (kept as printed)

- PDF 290, line 2: "womit die Nichtfortsetzbarkeit der Reihe (3) bewiesen ist." The argument
  proves it for (2) ((3) was non-continuable by hypothesis). Zoomed: the page prints (3).
  Kept, with a comment.
- PDF 288: the first Satz opens with „ and the page has no closing mark after "fortsetzbar ist."

## Judgments for the reviewer

- **Quotation marks around the Sätze** (PDF 288, 290): not reproduced. The second Satz's „ … “
  enclose two displays, which `q` cannot hold, and the first has no closing mark; the
  `theorem` block marks the statement. Comments before each theorem say where the marks are.
- **"Satz:" run-in head** (PDF 290) ends the sentence "… und führt dann zu dem"; that
  sentence is a paragraph of its own before the theorem.
- **Footnote on PDF 290** has two paragraphs; joined into one `fn` (comment at the join).
- **Paragraph across PDF 291/292**: "Demnach ist …" at the top of PDF 292 is set flush left,
  so it is taken as the continuation of the paragraph, not a new one.
- **Display (4)** (PDF 289): its second line, the bracket "(0 ≦ ϑ_n = e^n − [e^n] < 1)", is
  set flush right on the page; here it is an aligned row with a wide indent.
- **≦** read as two-bar on 600-dpi zooms at (4), z = ϑ_n/e^n ≦ ½ (PDF 289) and (8) (PDF 291):
  `\leqq` per conventions.
- **ν**: integer indices (a_ν, λ_ν, "alle andern ν") written `\nu` per conventions.
- Faint marks kept at their sensible reading: a speck at the upper right of the Σ in the last
  display of PDF 289; a speck under e^{[n]} in (e^n − e^{[n]})e^{−n} (PDF 291); a speck in the
  subscript of the second λ_ν in (5) (PDF 290); a dot after "für" in "das gleiche für die"
  (PDF 290), not transcribed.
- Letterspaced words ("Satz", "Beweis", "Nagasaki") are typography: not marked up; comments note them.
- Byline "Von Konrad Knopp in Tsingtau." kept in a comment; `<author>Konrad Knopp</author>`.
- Article title in footnote 3 left plain (printed without quotes or italics); journal names
  in footnotes 1 and 3 are `pubtitle`. Landau's title in the text, printed in „ “, is `q`.

## Unreadable

Nothing.

## References outside the book

Footnote 1 (Landau, Sitzungsber. Bayr. Akad. 1906) and footnote 3 (Knopp, Crelle 138) are
outside this volume; no XREF comments needed. "den zweiten Satz" in the footnote on PDF 290
is the entry's second theorem, left as words.

## Renumbered divisions

None.

## Conventions to add

- A Satz whose statement is enclosed in „ … “ across displays: drop the marks and say so in a
  comment (the `theorem` block carries the meaning).
