# Notes: holmgren-1910

E. Holmgren, *Das Dirichletsche Prinzip und die Theorie der linearen Integralgleichungen.*
Printed pages 498–513, PDF 502–517. The whole article: from its heading at the top of PDF 502
to the closing rule on PDF 517. The next article (lichtenstein-1910) begins on PDF 518.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 502 517`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked against the page images; every formula read from
  300-dpi zooms (600 dpi for the doubtful spots listed below). File:
  `source/entries/holmgren-1910.ptx`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per page checked against the scan (main text): 502:1, 503:6, 504:8, 505:9,
  506:5, 507:6, 508:4, 509:6, 510:1, 511:7, 512:3, 513:7, 514:6, 515:5, 516:6, 517:3. The file
  has the same counts.

## Structure

- Three introductory paragraphs go in the chapter's `introduction`. The numbered articles
  1.–11. are `section`s with `<title/>` (ids `holmgren-1910-s1` … `-s11`). The text cites
  them as "Nr. 6", which is an `xref text="custom"`.
- "Problem A₁." (PDF 502) and "Problem A₂." (PDF 508) are spaced run-in heads, so each is
  a `problem` block titled <m>\mathrm{A}_1</m> / <m>\mathrm{A}_2</m>. PreTeXt prints its
  own "Problem" heading and number. The text's references to A₁/A₂ are `xref`s. A₃, A₄, …,
  B₁, B₂, B₃ are only named in the text, never set as blocks, so they stay as text.
- "Fundamentallemma:*)" (PDF 504) is a `lemma` titled "Fundamentallemma", whose statement
  is display (7). "Beweis." is a `proof`, which ends with "Das Lemma ist somit bewiesen."
  (PDF 505). The footnote *) printed on the heading hangs at the start of the statement,
  since a title cannot hold a footnote.
- Equations (1)–(28) run once through the article, all `number="yes"`.
- The two lists "1." and "2." in Nr. 6 (PDF 510) are an `ol` with `marker="1."`.

## Judgments for the reviewer

1. **Footnote displays set inline** (PDF 503, 507, 508, 510, 511, 515, 517): a PreTeXt
   `fn` cannot hold an `md`, so each display printed in a footnote is an inline
   `<m>\displaystyle …</m>`. A two-line display uses `aligned`. This follows
   bernstein-1910 and blaschke-1910, and each place has a comment.
2. **Footnote marks inside displays.** The marks after (11) (PDF 506), (12) (PDF 507),
   (15) (PDF 509) and (19) (PDF 511) are printed inside the display. Each `fn` therefore
   follows its display, with a comment.
3. **φ in footnote, PDF 510**: in <m>A_{ik} = \int \varphi_i(s) u_k ds</m> the letter at
   600 dpi has the shape of φ, not the ψ used everywhere else. It is kept as φ
   (`\varphi`). The sense calls for ψ_i, so the reviewer should look at it.
4. **ρ** (PDF 504–505): written `\rho`, the plain form (the glyph could also be read as ϱ).
5. **ε** (footnote, PDF 515): written `\varepsilon`.
6. **Problem labels** use roman capitals (`\mathrm{A}_1`). In the footnote on PDF 512 the
   A of "Problem A_n" is italic. It is set roman like the rest, with a comment.
7. **Page-reference footnotes** are links to the footnote they mean:
   "Siehe Fußnote S. 506" (PDF 503) and "Beweis siehe S. 506, Fußnote" (PDF 508) go to
   fn-15 (PDF 510). "Vergl. Fußnote S. 499" (PDF 504) goes to fn-5 (PDF 503).
   "siehe Fußnote *) S. 503" (PDF 509) goes to fn-11 (PDF 507). "in Note **)" (PDF 502)
   goes to fn-2.
8. Paragraph breaks follow the first-line indents of the scan. Where a line after a display
   starts at the margin ("Wird n jetzt …", "Wie vorher …", "Die c_r sind …"), the paragraph
   carries on.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 503, footnote: `|ab| < ½(a²+b²)` and the bound on |J(u)| use a plain <, not ≦.
- PDF 509, (16): <m>\psi_2(s) = \lambda_2 \int K(s,t)\psi_2(t)\, ds</m>. The page prints
  "ds", where the sense needs "dt".
- PDF 509: "durch Einsetzen in (8)", where (7) may be meant.
- PDF 508: <m>J(u_n) = \frac{1}{\lambda_2}</m>, with no lim (compare (4)).
- PDF 513: the condition for Problem B₂, <m>\int \psi_{-1}(s) u(s) ds</m>, is printed
  without "= 0".
- PDF 514, (24): <m>c_1\psi^{(1)}(s) - c_1\psi^{(2)}(s)</m>. The second coefficient is printed
  c₁ (600-dpi zoom), where c₂ is meant.
- PDF 514: "uud" for "und" (zoomed).
- PDF 510, footnote: the list of intervals reads "a₁b₁, ⋯, a₂b₂, ⋯, a_nb_n".
- PDF 507: the first display of Nr. 4 uses s both as the fixed argument and as the
  variable of integration. This is the author's notation, kept.

## Faint or broken marks (sensible reading kept, comment in the file)

- PDF 507, footnote: "befriedigen". The first e is damaged and looks like an inverted e or an a.
- PDF 507, footnote: "Besitzt". The first t is broken and looks like an i.
- PDF 505: a speck over the minus sign in <m>J(u_n') - \frac{1}{\lambda_1}</m>.
- PDF 515, footnote: the full stop after "widerspricht" is faint.
- PDF 504: a mark after "erfüllt werden." is read as a full stop.

## OCR corrections worth knowing

The OCR read "Bd. 50" for the printed "Bd. 59" (PDF 502), "S. 446" for "S. 445"
(PDF 511), "Aus (16)" for "Aus (15)" (PDF 509), "Arkiv für" for "Arkiv för" (PDF 504) and
"Lösang" for "Lösung" (PDF 512). The page image was followed in each case.

## Cross-references outside the book

Hilbert's *Festschrift* (Math. Ann. 59), Gött. Nachr. 1904, Schmidt (Math. Ann. 63, § 2,
§ 12, S. 441, 445), Riemann–Weber, Mason, and Arkiv för matematik 1904/1906 are all
outside this book. Each carries an `XREF` comment saying so.

## Renumbered divisions

None. The articles 1.–11. are sections numbered 1–11, as printed.

## Conventions to add

- Displays printed inside footnotes: inline `<m>\displaystyle …</m>` (with `aligned` for
  several lines), with a comment, as bernstein-1910 and blaschke-1910 already do.
- A footnote mark printed inside a display: the `fn` follows the `md`, with a comment.

## Unreadable

Nothing.
