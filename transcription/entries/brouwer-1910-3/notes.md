# Notes: brouwer-1910-3 (Berichtigung, printed p. 180, PDF 184)

## What was done
- Read the skill (SKILL.md, scans.md, pitfalls.md) and conventions.md.
- The entry is the lower part of PDF 184, after the rule that closes brouwer-1910-2
  ("Amsterdam, August 1909."), and runs to the foot of the page. brouwer-1910-4 begins on PDF 185.
- Prose from the OCR checked line by line against zooms at 300 dpi; the formula in the
  last line read at 600 dpi.
- Wrote manifest.md and source/entries/brouwer-1910-3.ptx. `./scan validate`: clean, every
  reference has its target.

## Title
- The placeholder title (from job.yml) had "S. 246-287"; the page prints "S. 246—267"
  (OCR read "246— 887"). Corrected to `246<ndash/>267` (the printed long dash between page
  numbers set as an en dash, for clarity). PDF 184.
- "Berichtigung" is in large type and the rest of the title in small type; all of it kept
  in the one `title`, as the placeholder had it.
- No byline is printed; `<author>L. E. J. Brouwer</author>` kept from job.yml, with a comment.

## Judgments for the reviewer (all PDF 184)
- Last line: "lese man ϱ(Q_n, Q_ω) statt ϱ(Q'_n, _nQ'_ω)". Written
  `\rho(Q_n, Q_\omega)` and `\rho(Q'_n, {}_nQ'_\omega)`.
  - The page prints the open-tailed ϱ; written `\rho` under the "plain, standard form" rule.
    Change to `\varrho` if the book prefers to keep the form (conventions has no rule yet).
  - Second subscript read as ω (rounded double bowl), not italic w.
  - The second Q of the wrong reading has a left subscript n and a prime: `{}_nQ'_\omega`.
- Grenze 𝔊: Fraktur capital G, `\mathfrak{G}`; Gebiete γ: Greek gamma.
- Line-end hyphenations joined: "ein-/eindeutig" (twice; "eineindeutig" is printed unbroken
  mid-line in the same paragraph), "Mannig-/faltigkeit", "hinzu-/zurechnen".

## References outside the book
- The title, "S. 247" and "S. 249" refer to Brouwer's Erste Mitteilung, Math. Ann. Bd. 67,
  not in this book: `<!-- XREF: ..., not in this book -->` comments. The one in the title sits
  inside the `title` element, after the printed text.

## Looks wrong in the original
- Nothing.

## Unreadable
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- ρ / ϱ: the book's rho is the open-tailed ϱ; proposed: write `\rho` (plain form) unless the
  reviewers decide to keep `\varrho`.
