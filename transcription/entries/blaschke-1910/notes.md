# Notes: blaschke-1910

Wilhelm Blaschke, *Über einige unendliche Gruppen von orientierten Berührungstransformationen
in der Ebene.* Printed pp. 204-217, PDF 208-221.

## What was done

- Pass 1: read every page image (PDF 208-221) beside the OCR (`./scan pagetext`); manifest in
  `manifest.md`. The entry starts at the heading on PDF 208 and ends with the footnote on
  PDF 221; Field's article begins on PDF 222.
- Pass 2: `source/entries/blaschke-1910.ptx` written whole. Prose from the OCR, read against
  the page images; all mathematics read from zooms (300-1200 dpi for the underlined/overlined
  point names on PDF 212). Page comments at each printed page. One macro added to
  `source/main.ptx`: `\arc{#1}` = `\overset{\frown}{#1}`.
- Figures: six crops, `assets/blaschke-1910-figure-1` … `-6` (PDF 208, 209, 210, 211, 212,
  214), each checked by viewing the cropped PDF; the printed "Fig. N." labels are left out of
  the crops (PreTeXt numbers the figures 1-6). Captions are empty (the original prints only
  "Fig. N."); each image has a `description`.
- Pass 3: `./scan validate` clean, every reference resolves.

## Counts

- Equations (1)-(10), all `number="yes"` (one run, matching the print).
- Unnumbered displays: 17 in the body. Displays per page, original vs file: 209: 4/4,
  210: 3/3, 211: 3/3, 212: 2/2, 214: 1/1, 215: 1/1, 216: 3/3, 217: 3/3, 218: 1/1,
  219: 3/3, 220: 2/2, 221: 1/1.
- Exception: the footnote on PDF 216 (to "durchläuft.") sets two formulas on lines of their
  own; PreTeXt allows no `md` inside `fn` (checked: validation rejects it), so they are
  inline `m` there, with a comment.
- Six `theorem`s (italic statements set as paragraphs of their own, no heading in the
  original): PDF 213, 214, 215, 218 (two), 219. Italic sentences inside running paragraphs
  (PDF 214 "Der Umfang u = ∫q dφ …", PDF 215 "Damit ist die allgemeinste …") are `em`.
- Ten footnotes.

## Looks wrong in the original (kept as printed)

- PDF 213: the theorem prints "Die Transformation N → N führt …" (no star on the second N;
  N → N* is meant). Confirmed on a zoom.
- PDF 218: "Dies hat daher zur Folge, daß dann auch V̲ geradlinig sein muß": an underlined V
  without a star, where V* seems meant. Confirmed at 900 dpi.
- PDF 221: "{[f(φ*)+g(φ*)] + [f(φ*+π)+g(φ*+π) = 2(r+ρ)}": the second square bracket is never
  closed.
- PDF 217, footnote: "(Vgl. Encykl. d. math. Wiss. III AB 4b. (G. Fano), S. 347." has no
  closing parenthesis.
- PDF 213: "Verhältnissse" (three s), confirmed on a zoom.
- PDF 215: "der gesamten Zylinder" (grammar as printed).
- PDF 220: "der aber nicht zu einem Vereine konstanter Breite V₁' ergänzt werden kann": the
  sense may want V'* here; kept as printed, not flagged as a misprint.

## For the reviewer to check

- **PDF 212, "daß gleichen Strecken m'm̲₁' = m̲'m̲₁' wieder gleiche …"**: at 1200 dpi a faint,
  short underbar shows under the first m₁, of the same form as the other underbars. Read as
  printed: `\overline{m' \underline{m}_1'}`. The sense (and the parallel starred equation
  just after it, m'*m₁'* = m̲'*m̲₁'*) suggest m'm₁' with no underbar; it may be a printer's
  slip or a speck. This changes the mathematics, so a person should decide.
- **Survey date**: the survey says "Signed Bonn, 23 July 1909"; the page prints "Bonn, den
  25. Juli 1909." (PDF 221, zoomed). Transcribed 25.
- **Crossed "+" read as ≠** (conventions): "{k ≠ 0}" in (5) (PDF 212), "{a ≠ 0}" (PDF 216
  footnote), "für die u₀ ≠ 0 ist" (PDF 215). All are relations.
- **κ** (PDF 215 "κ·u₀", "wo κ die Reihe …"; PDF 216 footnote "κa·2π", "{κ = ±1, ±2, ⋯}"):
  the glyph is a small kappa, not an italic x (which on the same pages has the curved
  crossing strokes); written `\kappa`.
- **ρ** (PDF 212 Krümmungsradius, PDF 220-221 "2ρ", "2(r+ρ)"): written plain `\rho`.
- **Arcs** over m m' etc. (PDF 212): written with the new macro `\arc` (a frown over the
  pair), not `\widehat`.
- **Braced systems** (PDF 211, (4), (5), (8), PDF 220): written as `cases`; in (5) the
  condition {k ≠ 0} stands to the right of the system as printed.
- **Speck read as nothing**: PDF 219, "den Verein V̇₁ umhüllt": a dot over V₁ looks like a
  speck; read as V₁ (comment in the file). PDF 215 "einen.Blick": speck, read "einen Blick".
- **Extra vertical space** (no heading) before the paragraphs beginning "Zunächst" (209),
  "Im folgenden" (213), "Einige Bemerkungen" (216), "Es liegt die Frage nahe" (217),
  "Es sollen jetzt" (218), "Ich möchte hier" (221): ordinary paragraphs, each marked by a
  comment; no divisions made.
- **Theorem classing**: the six italic stand-alone statements are `theorem` (standing rule);
  PreTeXt will print a heading ("Satz"/"Theorem" with a number) that the original does not.
  The theorem on PDF 215 is followed in the same printed paragraph by upright text ("Diese
  Abbildungen N → N* nennen wir umfangstreu im weiteren Sinne."), which is a paragraph
  after the theorem here.
- **Figure references** printed "Fig. 1a", "Fig. 1b", "Figur 3a", "Fig. 3a", "Fig. 3b",
  "Fig. 4.", "Fig. 5", "Fig. 6", "Figur 2" are `xref text="custom"` with the printed words.
- **Hyphenation**: "so-/daß" (PDF 216) joined to "sodaß" as on PDF 213; "umfangs-/treue"
  (PDF 220) joined; "nicht-/antitaktische" (PDF 219) kept hyphenated, as the entry prints
  "nicht-konstante" mid-line; "ein-eindeutig" (PDF 216) is hyphenated mid-line and kept,
  while "eineindeutig" elsewhere is kept as printed.
- Footnote titles: "Sitzungsber. der niederrhein. Ges. f. Natur- und Heilkunde",
  "Encykl. d. math. Wiss." (twice), "Geom. d. Berührungstransformationen", "Archiv f. Math.
  u. Phys." are `pubtitle`; the forthcoming paper's title „Zur Laguerreschen Geometrie …“
  is `q`.

## Renumbered divisions

None (the article has no divisions).

## Conventions to add

- Underlined point and curve names (E̲, m̲, V̲, l̲, distinct objects from E, m, V, l):
  `\underline{}`. Arcs over a pair of points: `\arc{}` (`\overset{\frown}{}`). Segments
  with a bar: `\overline{}`.
- Small kappa (κ) as `\kappa`; the arrow "—►" of a mapping E → E* as `\rightarrow`.
- A formula set on its own line inside a footnote is written inline (`fn` takes no `md`),
  with a comment.

## Unreadable

Nothing.
