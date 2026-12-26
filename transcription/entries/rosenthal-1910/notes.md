# Notes: rosenthal-1910

Artur Rosenthal, "Über das dritte Hilbertsche Axiom der Verknüpfung.", printed pages
223–226, PDF 227–230. The article takes whole pages (title at the top of PDF 227, last
line and closing rule on PDF 230; Landsberg begins on PDF 231).

## What was done

- Pass 1: read all four page images beside the OCR; manifest in `manifest.md`.
- Pass 2: transcribed into `source/entries/rosenthal-1910.ptx`. Prose from the OCR checked
  against 300-dpi zooms of every paragraph and every footnote. Mathematics (point letters, plane
  letters, ≡, overlines) read from the zooms. Figures cropped:
  `assets/rosenthal-1910-figure-1` (PDF 228, box 68 116 148 112 pt) and
  `assets/rosenthal-1910-figure-2` (PDF 230, box 50 106 192 82.5 pt).
- Pass 3: `./scan validate` is clean; every reference has its target.

Counts: 2 sections, 2 theorems, 2 proofs, 2 figures, 8 footnotes, 0 displays (the
article sets no formula on its own line; checked on each page).

## Structure and judgments for the reviewer

- **Opening** (axiom I 3 quoted, before the heading "I."): `introduction` of the chapter.
- **"I." and "II."**: sections with empty titles (see "Renumbered divisions").
- **First "Satz:"** (PDF 227, letter-spaced run-in, unnumbered): `theorem`; PreTeXt adds a
  number. Its "Beweis:" is a `proof`, running to "Hiermit ist unser Satz vollständig
  bewiesen." (PDF 229).
- **Second statement** (PDF 229, italic, no heading, introduced by "der Beweis des folgenden
  Satzes:"): `theorem`, by the standing rule on statements without a heading; its
  "Beweis:" on PDF 230 is a `proof`.
- **Case labels** a), b), c) and α), β): kept as text at the start of plain paragraphs, not
  as lists, since the cases nest (α), β) under each letter) and run across pages.
- **Figures** are placed inside the proofs, after the paragraph they stand beside on the
  page (Fig. 1 beside the end of case a) β) on PDF 228; Fig. 2 beside the first
  paragraph of the proof on PDF 230). The printed captions are only "Fig. 1." and "Fig. 2";
  the `caption` is empty, and PreTeXt's own figure number replaces the label. The footnotes
  "Vgl. Fig. 1." / "Vgl. Fig. 2." are `xref`s to them with the printed text.
- **Letter-spaced (gesperrt) words**: in upright text written `<em>` with a comment
  ("ersten", "Satzes", PDF 229); inside italic passages (the two theorem statements, the
  italic axiom line in II) left plain with a comment saying which words are spaced, as in
  faber-1910. The run-in heads "Satz:" and "Beweis:" are letter-spaced too.
- **Hilbert's axiom labels** ("I 8", "(I 6 u. I 4)", "II 4", "I 3b", "[I 7]") are roman text.
  They point into Hilbert's *Grundlagen der Geometrie*, 3rd ed., outside the book: one
  comment at the top of the file says so, and the citation in footnote 1 carries the XREF
  comment, rather than a comment on each of some forty labels.
- **ε** for the plane is written `\varepsilon` (the printed glyph is the curly ε). The
  plane in the quoted axiom I 4 ("eine Ebene α", PDF 228) has the same shape as the α)
  labels (zoomed at 600 dpi), so `\alpha`, as the conventions file says for this entry.
- **E′** (PDF 228, "statt E′ nunmehr E"): the prime is worn and looks broader than the
  other primes; read as the same E′ as in the lines above.
- **Overlines**: on PDF 230 the lines AB, BC, CA, AC, BD and the segments DB, BC are
  printed with a bar over the letters: `\overline{AB}` etc. Not on PDF 227–228, where
  lines and planes are written (ABD) etc. without bars; kept as printed.
- **Hyphenated words** joined: Verknüpfung, nämlich, gelegenen, bestimmen, Gerade, ausgeschlossen,
  axiomatischen, verzichten, betrachtenden, Geraden, Gebilde, existieren, voneinander,
  miteinander.

## Faint marks (kept at their sensible reading)

- PDF 228, "(I 7)·": the full stop is printed as a raised dot; written ".", with a comment.

## Looks wrong in the original (kept as printed)

- PDF 230, footnote *): "I 3b ist unabhängig von der oben gegebenen Fassung von 1 3a!" —
  the second label is printed with the digit 1 (flagged top, confirmed at 600 dpi), where
  the author means the Roman I. Kept as "1 3a", with a comment.

## Unreadable

Nothing.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. | 1 (section) | `rosenthal-1910-section-1` |
| II. | 2 (section) | `rosenthal-1910-section-2` |

The one reference to a division, "der unter I bewiesene Satz" (PDF 229), is an `xref`
with `text="custom"` to `rosenthal-1910-section-1`, showing "I".

## Conventions to add

- The curly epsilon used for planes (Rosenthal's ε) is `\varepsilon`.
- Letter-spaced words inside an italic passage: left plain with a comment (as faber-1910
  already does); in upright text: `<em>` with a comment.

## Macros

None added.
