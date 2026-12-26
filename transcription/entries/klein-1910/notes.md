# Notes: klein-1910

Felix Klein, Achter Bericht über die Herausgabe von Gauß' Werken, printed pp. 444–445
(PDF 448–449). Root `chapter xml:id="klein-1910"`.

## What was done
- Pass 1: read both page images with the OCR text; manifest in `manifest.md`. The entry has
  no mathematics, divisions, figures or numbered items: nine paragraphs and three footnotes.
- Pass 2: prose from the OCR, every line checked against 300-dpi zooms (heading, both
  footnote blocks, the whole of PDF 449's body). Page comments for 444 (PDF 448) and
  445 (PDF 449); the page turn falls inside the paragraph "Das Gauß-Archiv …".
- Pass 3: `./scan validate` clean, every reference has its target.

## OCR errors corrected (read on the zooms)
"Feuıx Kreis" → Felix Klein; "8. 338— 836" → "S. 333—336" (PDF 448 footnote; the zoom
shows "Bd. 63, S. 333—336"); "Stückel" → Stäckel (PDF 449, three places); "Szabö6" →
Szabó; "versitüt" → versität; "Herın" → Herrn; "€. Schilling" → C. Schilling; "Ölbers" →
Olbers; "Wiss," → "Wiss.,"; "elements" → elementa; "Väsärhely" → Vásárhely; "**," → "**)".

## Judgments for the reviewer
- **Footnote on the heading** (PDF 448): the *) stands after "Achter Bericht." in the title.
  PreTeXt allows no footnote in a title, so it hangs on the first words of the text
  ("… erstatteten Bericht"), with a comment.
- **Byline**: "Von Felix Klein in Göttingen." kept in a comment; `<author>Felix Klein</author>`.
- **Apostrophe in "Gauß'"** (title and PDF 449): typed as the keyboard apostrophe U+0027, as
  PreTeXt's validation asks; the print shows a typographic one.
- **Line-end hyphens joined**: vergriffen, nachträglich, vermeiden, sinnentstellenden,
  Druckfehlerverzeichnis (PDF 448, "Druckfehler-" / "verzeichnis"; the word occurs nowhere
  else, joined as a compound), berichten, Übersiedelung, Bereicherung, Universität,
  Petersburger, Nachrichten, willkommene.
- **The list of gifts** (PDF 449, "einen Originalbrief …", "drei Originalbriefe …") is printed
  as indented paragraphs beginning in lower case after "dem Gauß-Archiv:"; kept as separate
  `p`s, not turned into a list.
- **Ranges** "S. 333—336" and "Seite 171—172" are printed with a dash; written `<ndash/>`.
  "1910. — Vergl." is `<mdash/>`.
- **"purae ... introducendi"** (PDF 449 footnote *): three spaced dots, written `<ellipsis/>`.
- **pubtitle** for: Nachrichten der K. Ges. der Wissenschaften zu Göttingen. Geschäftliche
  Mitteilungen; Math. Ann. (twice); Bolyai's Appendix and Tentamen titles; Briefwechsel
  zwischen Gauß und Wolfgang Bolyai; Nachrichten der K. Ges. der Wiss., Math.-Phys. Klasse;
  Wilhelm Olbers, sein Leben und seine Werke. All are printed in roman type; the markup
  follows the standing rule for titles.
- "berühmtem Appendix" (PDF 449) is printed so and is grammatical; kept.

## Cross-references
- The seventh report (Math. Ann. Bd. 63) is not in this book: two
  `<!-- XREF: Mathematische Annalen Bd. 63, siebenter Bericht, not in this book -->`.

## Looks wrong in the original
Nothing confirmed. (The running head of PDF 449 prints "VIII.", omitted as a running head.)

## Renumbered divisions
None.

## Conventions to add
- Keyboard apostrophe (U+0027) for a printed apostrophe such as "Gauß'", since PreTeXt's
  validation warns on U+2019.
- Page ranges printed with a dash ("S. 333—336") are written `<ndash/>`.
