# Notes: brouwer-1910-2

## What was done

- Pass 1: read PDF 180–184 (page images and OCR), wrote `manifest.md`. The entry runs from
  the title on p. 176 (PDF 180) to "Amsterdam, August 1909." on p. 180 (PDF 184); the
  Berichtigung below it (brouwer-1910-3) is not included.
- Pass 2: wrote `source/entries/brouwer-1910-2.ptx`. Prose from the OCR, checked line by line
  against 300-dpi zooms of every paragraph and footnote; η_e and *ω + ω zoomed at 600 dpi
  (PDF 181). Page comments for printed pp. 176–180.
- Pass 3: `./scan validate` is clean; every reference has its target.

Counts: 0 displays on every page (none in the file); 5 footnotes; 1 lemma, 4 theorems;
no figures; no macros added to `main.ptx`.

## OCR errors corrected (the page prints the right word)

Kontinnuum → Kontinuum (PDF 181); nümlich → nämlich, Zrit → Tritt, einsigen → einzigen,
zusammenzieben → zusammenziehen, sls → als (PDF 182); Dimensionensahl → Dimensionenzahl
(PDF 184); XVII 1 → XVIII 1 in the footnote (PDF 180); η read as "»"/"n," and E_1/E_2 as "E,".

## Judgments for the reviewer

1. **Hilfssatz as `lemma`** (PDF 182): the text says "folgender Hilfssatz bewiesen:", followed
   by an italic statement in quotation marks without a heading. Marked up as `lemma`
   (standing rule), quotation marks kept as `<q>`, the footnote *) after the closing quote.
2. **The four "Sätze" as `theorem`s** (PDF 183–184), each with its quotation marks as `<q>`.
   The first one runs across the page break; its page comment is inside the statement.
   PreTeXt numbers lemma and theorems 1–5; the original numbers nothing.
3. **"Erster Fall." / "Zweiter Fall."** (PDF 182, 183) are letter-spaced run-in words, not a
   block's name; kept as `<em>` words starting their paragraphs (scans.md: spaced run-in
   heads that are not a block's name stay words of the paragraph).
4. **"Amsterdam, August 1909."** (PDF 184), letter-spaced, is a plain closing paragraph.
5. **η_e** (PDF 181, three times): the subscript is a small e at 600 dpi; written `\eta_e`.
   On PDF 180 the same type is printed as plain η.
6. **\*ω + ω** (PDF 181, 183): an asterisk set high before ω (the reverse order type);
   written `{}^{*}\omega + \omega`.
7. **Hyphenation**: "nicht-/singuläre" (PDF 181) joined as "nichtsinguläre", matching
   "nichtsingulären" printed mid-line in the next lines. "Anfangs-, wie ein Endsegment"
   keeps its hyphen (mid-line, a suspended compound).
8. **Italic part-word**: footnote on PDF 181 prints "*Teil*menge" with only "Teil" italic;
   kept as `<em>Teil</em>menge`.
9. **"eben"** (PDF 181, "der eben genannten Art"): the n is damaged in the print (OCR
   "ebeır"); kept at its sensible reading with a comment.
10. **References**: "Math. Ann., Bd. 68, S. 422" (Brouwer's note "Zur Analysis Situs") is
    outside this book: `<!-- XREF: ... not in this book -->`. The footnote "Dieser Band,
    nächster Aufsatz" links "nächster Aufsatz" to the whole entry `brouwer-1910-4`.
    "Amsterdamer Berichte" and "Math. Ann." are `<pubtitle>`.

## Looks wrong in the original

Nothing found.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Letter-spaced (gesperrt) run-in words such as "Erster Fall." that are not a block's name:
  `<em>`, inside their paragraph (used here, PDF 182–183).
- A place-and-date line closing an article ("Amsterdam, August 1909."): a plain final `<p>`
  with a comment (used here, PDF 184).
