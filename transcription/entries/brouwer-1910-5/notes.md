# Notes: brouwer-1910-5

Entry: Berichtigung zu dem Aufsatz von L. E. J. Brouwer: „Über eineindeutige, stetige
Transformationen von Flächen in sich", S. 176—180 dieses Bandes. Printed p. 592, PDF 596.

## What was done

- Pass 1: read the OCR of PDF 596 and a 300-dpi zoom of the whole entry (it is nine lines);
  manifest written.
- Pass 2: transcribed the title and the four corrections into
  `source/entries/brouwer-1910-5.ptx`, every word read against the zoom. Located each
  corrected line in brouwer-1910-2 by counting lines on PDF 180, 181 and 183 (`./scan lines`):
  each line holds exactly the words the correction quotes, so the targets are certain.
- Pass 3: `./scan validate` is clean; every reference has its target.

No mathematics, displays (0 on the page, 0 in the file), figures or footnotes.

## OCR errors corrected (the page is clear)

"Tranaformationen" → Transformationen; "3. 176" and "8. 176/177/179" → S.; "2.9" → Z. 9;
"approzi-/wierenden" → approximierenden; "geschrünktes" → geschränktes. The line
"[set sideways on the page: ng]" is noise from the page edge.

## Judgments a reviewer should check (all PDF 596)

- "approxi-/mierenden": a line-end hyphen, joined (the word is printed whole earlier in the same line).
  A speck to the left of "mierenden" is dirt, not a mark.
- "S. 176—180" in the title written with `<ndash/>`, as brouwer-1910-3 does.
- The Z. 16 line prints "statt„sich" with no space before the quote; written with a normal
  space (typography).
- The entry is set in small type; recorded in a comment only, as in brouwer-1910-3.
- The title refers to the whole entry brouwer-1910-2 but carries no `xref` (a link inside a
  chapter title would go into the TOC and running heads); a comment in the file names the
  entry. If the reviewers want the link, it would have to go in the title.
- The four page/line references point into paragraphs of brouwer-1910-2 that have no
  `xml:id`, and I may not edit that file, so they are XREF comments naming the page, line
  and the paragraph's opening words. If ids are added there, these can become `xref`s.

## Looks wrong in the original

Nothing.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

None.
