# Notes: contents (Inhalt des neunundsechzigsten Bandes), PDF 3–4

## What was done
- Pass 1: read both page images and the OCR text, which is poor on these pages (the leaders scramble it: "Korvensnksen", "Flüchen", the Koebe line nearly lost). The manifest is in `manifest.md`.
- Pass 2: every row read from 300-dpi zooms of the page images (the text in strips, and the page-number column on its own), and doubtful marks at 600 dpi. Written to `source/entries/contents.ptx` as a `preface` holding a subtitle paragraph and one two-column `tabular` (entry | Seite), 30 rows (16 on PDF 3, 14 on PDF 4). Each page number is an `xref text="custom"` to the entry it names, so the links follow the printed numbers. Page comments `<!-- page [III] (PDF 3) -->` and `<!-- page IV (PDF 4) -->`.
- Pass 3: `./scan validate` is clean, and every reference has its target. (The first run reported an `xml:id` that `tabular` does not allow, and two typographic apostrophes (U+2019) in "Gauß'" and "Grassmann's", which PreTeXt asks to be written as U+0027. All three are fixed.)

## Looks wrong in the original (kept as printed)
- PDF 3: Brouwer's second article is listed as "Über eindeutige, stetige Transformationen von Flächen in sich"; the article's own title (survey, brouwer-1910-2) is "eineindeutige". Checked at 600 dpi: the page prints "eindeutige".

## Faint or damaged marks (sensible reading kept, each with a comment in the source)
- PDF 3, the same Brouwer row: the r of "Über" is broken, so that it looks like "Übei".
- PDF 3, Faber: a speck over the n of "in" ("iñ").
- PDF 3, Holmgren: a speck under the i of "Dirichletsche".
- PDF 4, Koch: stray marks over the e of "Hilbert" and among the leaders.
- PDF 4, Koebe: stray marks (perhaps a reader's) around "Uniformisierung" and "(Mit 18 Figuren im Text)". The digits 18 can be read through them at 600 dpi.
- PDF 4, Lichtenstein: specks over the C of "Charlottenburg" and the i of "zweidimensionalen".
- PDF 4, Reye: the period in "i. E." is faint and low but present.
- PDF 4, Riesz: a speck under the h of "Untersuchungen".

## Judgments for the reviewer
- Bold author names → `<alert>`. The letter-spaced names in "Berichtigung von Paul Koebe" and "Berichtigung von L. E. J. Brouwer" → `<em>`. (PDF 3–4)
- Brouwer's ditto rule (a long rule standing for his name, three rows on PDF 3) → `<mdash/><mdash/><mdash/>`.
- Dotted leaders and the short ornamental rule under the subtitle are left out. The column head "Seite", repeated at the top of PDF 4, is printed once.
- Line-end hyphens: "Grund-/lagen" (Hellinger, PDF 3) → "Grundlagen", as in the Toeplitz row; "Integral-/gleichungen" (Landsberg, PDF 4) → "Integralgleichungen", as in the Holmgren row.
- Hellinger–Toeplitz is listed twice (under each name); both rows link to `hellinger-1910`.
- "Berichtigung dazu" (592) → `brouwer-1910-5`; "Berichtigung von L. E. J. Brouwer" (180) → `brouwer-1910-3`; "Berichtigung von Paul Koebe" (81) → `koebe-1910-2`.
- The survey's note on brill-1910 is confirmed: the printed page number is 538, not the OCR's 588.

## Renumbered divisions
None.

## Conventions to add
- Contents list: a `tabular` with columns of 88% and 12%, a header row "Seite", authors' bold names as `<alert>`, page numbers as `xref text="custom"` to the entries, and leaders left out.
- A ditto rule standing for a repeated author name is written `<mdash/><mdash/><mdash/>`.
- A typographic apostrophe (Gauß', Grassmann's) is written as U+0027, as PreTeXt's validation asks.
