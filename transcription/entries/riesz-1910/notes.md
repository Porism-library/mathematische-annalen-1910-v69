# Notes: riesz-1910

F. Riesz, *Untersuchungen über Systeme integrierbarer Funktionen.*, printed pages 449–497,
PDF 453–501. File: `source/entries/riesz-1910.ptx`.

## What was done

- Pass 1: read every page (OCR from `./scan pagetext`, layout from the page images) and wrote
  `manifest.md` (divisions, the 18 theorem-like blocks — 16 theorems, 1 definition, 1 principle — equation labels, notation).
- Pass 2: transcribed the whole entry from its heading (top of PDF 453) to its end (PDF 501;
  Holmgren begins on PDF 502). Prose from the OCR checked line by line against 300-dpi zooms;
  all mathematics read from the zooms, with 600-dpi zooms for doubtful exponents, limits and
  relation signs. Page comments `<!-- page N (PDF M) -->` at every printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`, no figures, no assets.

## Structure

- Byline → `<author>Friedrich Riesz</author>`; the full byline "Von Friedrich Riesz in Budapest." is in a comment.
- The Inhaltsverzeichnis and the unnumbered Einleitung are in the chapter's `introduction`
  (headings as paragraphs, as in hellinger-1910). The contents list links each line to its section.
- §§ 1–16 → sections 1–16 (`riesz-1910-sec-N`). The § 1 footnote on the heading is hung on the first word "Wir".
- Unheaded italic statements ("Wir beweisen den Satz: …") → `theorem` (one `definition`, PDF 469;
  the Übertragungsprinzip, PDF 501, → `principle`). "Satz I./II./III." (PDF 496–498) → `theorem` with
  titles I, II, III; Satz I's "Beweis." → `proof`. Other proofs are plain paragraphs, as printed.
- Footnotes of two paragraphs (PDF 454, 459, 488) are joined into one `fn`. Footnotes printed on a
  display (PDF 454, 459, 460, 470) are hung right after the display.

## Renumbered divisions

None.

## Equation labels

- (1)–(32): `number="yes"`, the build's numbers match the page.
- From PDF 482 the printed labels run **(35), (34), (35), (36), …** (no (33)). Probably a misprint of
  (33) as (35) on PDF 482 (confirmed at 600 dpi). Kept as printed: all labels from there on are hand-written
  `\tag{}`; the two (35)s are `riesz-1910-eq-35a` (PDF 482) and `riesz-1910-eq-35b` (PDF 483), and
  each reference points to the one its context means (PDF 482 "durch die Ungleichung (35)" → 35a;
  PDF 483 "auf das System (35)" → 35b).
- The Volterra equation φ(x) − λK[ξ(x)] = f(x) (PDF 498) has no printed label, but PDF 499 cites it as
  "(53)". It is transcribed unlabelled, with id `riesz-1910-eq-53`, and the "(53)" is an xref to it.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 454: "ihre Produktintegrale = 0 and ihre Quadratintegrale" — "and" for "und".
- PDF 460, (5): the second factor on the right has a closing bracket and no opening one.
- PDF 462: "welche nur abzählbar endlich viele verschiedene … Werte besitzt".
- PDF 466, (14): the sum runs from k = 1 to m − 1; the sums that follow run from k = 0.
- PDF 467: δ(a − b) in two displays (for b − a); kept.
- PDF 471: "F(0) = 0" where F(a) = 0 is meant (a reader pencilled "a?" in the margin).
- PDF 473, (20): ξ⁰ in the first line, ξ₀ in the second.
- PDF 474, (21): lower limit of the integral printed p (for a).
- PDF 475: exponent p/(p−1) in the first quotient, 1/(p−1) in the second; in (24) the exponent of |f|
  is p/(p−1), where (25) and (27) have 1/(p−1).
- PDF 478: in the Satz of § 10 the exponent of M is 1/(p−1), where (21) has p/(p−1) (a reader pencilled a p over the 1).
- PDF 480: "Frèchet" with a grave accent in the text (the footnote has "Fréchet").
- PDF 483: "der in § 12 benutzten speziellen streckenweise konstanten Funktionen". The functions are probably those of § 11. The xref goes to § 12 as printed.
- PDF 485: |T[f(x)]^p and |𝔗[g(x)]^{p/(p−1)} are printed without their closing bars. The same happens in (52), PDF 498.
- PDF 488: "Die entsprechende Transformation E ± 1/M_K" — K missing.
- PDF 490: "ξ(y) − λ∫K(x, y)ξ(y)dy = Nullfunktion" — ξ(y) on the left, as printed.
- PDF 491: "Hilfssatzes des § 11", probably (15) in § 6. Then "auf Grund von (16)", probably (15). Both are kept and linked as printed.
- PDF 496, 497: {𝔎[f(x) − f_i(x)} and {𝔎̄[f̄(x) − f̄_i(x)} have no closing square bracket.
- PDF 497: in the proof of Satz II the bracket |λ|[∫|K[ξ_i]|² dx] has no exponent 1/2 (on PDF 499 the same inequality has one).
- PDF 498: φ(x) − λK[ξ(x)] = f(x), φ on the left where ξ is meant.
- PDF 499: "Nehmen wir an, es wäre dies für (34) der Fall" — (49) probably meant. The xref goes to (34) as printed.

## Faint, broken or pencilled marks (read at their sensible reading, comment in the file)

- PDF 455 fn: "Bd. 30", the 3 damaged.
- PDF 458: "isi" in the OCR is a worn "ist".
- PDF 461: "integrierbar," with r and comma broken; PDF 462 the h of h*(x) broken; PDF 463 "allen" with blotted n.
- PDF 467: the second subscript n in the numerator of φ_n looks like ν, read as n. A pencil mark covers the a of δ(a − b) in the first line of the three-term display; read as a from the same term on PDF 468.
- PDF 482 and 484: pencil over a g and over "dx," — the printed glyphs are legible beneath.
- PDF 499: "wenn a ≠ c": the crossed sign looks like +, written `\neq` per the conventions (the book's own example).

## Judgments a reviewer should check

- The italic M in "meßbaren Menge M" (PDF 458) and in M_{n,δ}[…] (PDF 467) is transcribed as italic M; all
  other set letters are Fraktur 𝔐 (as the conventions say).
- PDF 469, the weak-convergence definition is a `definition` block. Its case labels a), b) are upright on the page and kept in the text.
- The Satz on PDF 482 ("Die Vorschrift … definiert somit eine lineare Transformation …") is set in italics as a paragraph of its own, so it is a `theorem`.
- The upper limit with an overline (PDF 468, 469, 470, 472, 478) is `\varlimsup`.
- The two stacked case constructions (PDF 480 "f(x, ξ) = 1/0 für x ≦/> ξ"; PDF 500 φ(x) = 0 / 𝔎[f(x)] für
  a ≦ x ≦ y / y < x ≦ b) are written with `\genfrac{}{}{0pt}{}`, as printed, without a brace.
- PDF 471, the bound "|x₁ − x₂|^{(p−1)/p} G": the exponent is read as (p−1)/p.
- (30) is one numbered `mrow` holding a braced `aligned` (the page prints one label for the braced pair).
- Display (23) is read as Γ^{1/p} (confirmed at 600 dpi).
- ν in "λ = μ + iν" (PDF 495) is Greek, read from the mathematics as the conventions say for v/ν.

## Conventions to add

- Fraktur capitals for transformations: 𝔗 → `\mathfrak{T}`, 𝔎 → `\mathfrak{K}`, the barred one `\bar{\mathfrak{K}}`.
- Overlined "sign" (Riesz's conjugate sign) → `\overline{\operatorname{sign}}`; plain sign → `\operatorname{sign}`.
- Overlined lim (limes superior) → `\varlimsup`.
- Roman-numbered "Satz I." → `theorem` with `<title>I</title>`.
- Printed limits written "lim_{n=∞}" kept with "=" in the subscript (`\lim_{n=\infty}`).

## Counts

- 16 sections, 1 introduction; 16 theorems, 1 definition, 1 principle, 1 proof; 45 footnotes.
- Equations: (1)–(32) numbered by the build; 20 hand-labelled displays: (35) twice, (34), and (36)–(52).
