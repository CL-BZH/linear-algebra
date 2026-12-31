# Style guide

Conventions shared by the book, its solutions volume and the Essentials.
All environments and macros are defined in `tex/style.tex` (and, for the
Essentials, `tex/essentials.tex`); the visual language is the one of the
companion books of the series (*Real Analysis*, *Topology*, *Measure
Theory*, *Functional Analysis*). Documents use only the environments
listed here.

## Structure of a chapter of the book

```latex
\chapter{Title}
\label{ch:slug}
\chaptersubtitle{One-line subtitle}

\begin{chapterintro}
  One paragraph of motivation, then "You will learn" + itemize.
  \prerequisites{...}
\end{chapterintro}

\section{...}   % motivation, definitions, results with proofs, examples

\begin{sources} matching sections of the textbooks \end{sources}
\begin{chaptersummary} itemize of the key results \end{chaptersummary}

\section*{Exercises}
\addcontentsline{toc}{section}{Exercises}
\begin{exercise} ... \hint{...} \end{exercise}
```

Labels are prefixed with the chapter slug: `slug:sec:...`, `slug:def:...`,
`slug:thm:...`, `slug:ex:...`, `slug:fig:...`, `slug:exr:N`. Cross
references use `\cref`.

Each exercise has a solution in `book/solutions/NN-slug.tex`, introduced by
`\solution{slug:exr:name}`; the solutions volume reads the numbers from
`book/main.aux` (package `xr-hyper`, prefix `book-`).

## Structure of a chapter of the Essentials

One file per chapter of the book in `book/essentials/`, opened by
`\esschapter{chapter label}{title}{what to retain, in one or two
sentences}`, in one column. The boxes (defined in
`tex/essentials.tex`) take the stars and the label of the book result
they restate: `\begin{essthm}[stars]{Title}{label}`. `essdef`, `essthm`,
`essex`, `essproof` (the idea of a proof worth knowing, a few sentences)
and `essmethod[stars]{what it does}` (numbered `steps`) are followed by
one `essexercises` box per chapter; `esspitfall` boxes sit next to the
results they concern. Rules:

- Every box is readable on its own, in full sentences: it states its
  setting ("Let $V$ be finite-dimensional and $T\in\Lin(V)$ \dots") and
  all its hypotheses. The book reference in the corner is a pointer, never a
  prerequisite.
- A definition box only defines; a result it needs is cited with `\bk`
  or given its own box.
- A proof box follows the book's proof, cut into `\emph{Step k.}` when
  it is longer.
- A pitfall gives the counterexample itself; an exercise line says what
  the exercise shows.
- A box is not packed: one idea per paragraph, each step of a proof in a
  paragraph of its own, conditions as a list, the main formula displayed.
- Stars: 3 core (statement by heart, and the proof idea if a box gives
  it; at most about a quarter of the boxes), 2 working knowledge, 1 recognise, 0 reference. They are proposed
  from how often a result is cited later in the book and the solutions,
  then adjusted by hand and against the weight the result has in standard
  textbooks of the same level, English and French.
- Nothing that is not in the book or its solutions.

## The textbooks

| Short name | Book |
|---|---|
| Axler | S. Axler, *Linear Algebra Done Right*, 4th edition, Springer (UTM), 2024 (open access) |
| Johnston | N. Johnston, *Advanced Linear and Matrix Algebra*, Springer, 2021 |
| Roman | S. Roman, *Advanced Linear Algebra*, 3rd edition, Springer (GTM 135), 2008 |
| Greub | W. Greub, *Multilinear Algebra*, 2nd edition, Springer (Universitext), 1978 |
| Loehr | N. Loehr, *Advanced Linear Algebra*, 2nd edition, CRC Press, 2024 (cited for universal mapping properties) |
| Weintraub | S. H. Weintraub, *A Guide to Advanced Linear Algebra*, MAA (Dolciani Mathematical Expositions), 2011 (cited for canonical forms) |
| Woerdeman | H. J. Woerdeman, *Advanced Linear Algebra*, CRC Press, 2016 (cited for constructions of new spaces) |
| Le Stum | B. Le Stum, *Algèbre linéaire et bilinéaire*, course notes, Université de Rennes 1, version of 2020 (cited for bilinear forms) |

The `sources` box at the end of a chapter gives section numbers for Axler
(for example 3E) and Johnston (for example 2.3 or 2.C), and chapter numbers
for the others.

## Choices

- Chapters 1–8 and 12–16 work over an arbitrary field `\F`; the
  inner-product chapters (9–11) over `\K` = R or C. Characteristic 2 is
  flagged where it matters (alternating against antisymmetric, symmetric
  forms and quadratic forms).
- Eigenvalues come from the minimal polynomial (Axler's route), without
  determinants; Chapter 5 introduces determinants through alternating
  forms, so that the characteristic polynomial is available in Chapter 6
  as a second description, and Chapter 15 comes back to them with exterior
  powers.
- Tensor products are defined by their universal property, then
  constructed (free vector space modulo relations, with the quotients of
  Chapter 4).

## Cross-references to the other books of the series

This book assumes only the language of sets and functions and the real
numbers (*Real Analysis*, Appendix A and Chapter 1); it defines the
complex numbers itself (Section 1.1, "The complex numbers"). *Advanced Calculus
for Machine Learning* (duality, inner products, spectral theorem,
multilinear algebra) and *Functional Analysis* (inner product spaces in
infinite dimension) may cite its results by name and number. Where a
topic continues in another book, a remark points there.

## Environments

| Environment | Use | Look |
|---|---|---|
| `theorem`, `proposition`, `lemma`, `corollary` | results that are proved | blue left bar |
| `definition` | definitions | green left bar |
| `example` | worked examples with numbers | orange left bar |
| `example*` | unnumbered worked example with a title (a proof or a method run on numbers), added without renumbering the results that follow | orange left bar |
| `remark` | side comments | unboxed |
| `intuition` | what a definition or result says, in words (not a worked example: use `example*`) | blue box "In words" |
| `keyidea` | the one thing to remember from a section | purple box |
| `pitfall` | common mistakes; misprints in a textbook | red box |
| `mlthread` | where the mathematics shows up in machine learning | teal box |
| `sources` | matching sections of the textbooks | brown box |
| `chapterintro`, `chaptersummary`, `chapterplan` | chapter frame | shaded / grey |
| `exercise` (+ `\hint`) | exercises of the book, numbered per chapter | plain |

## Notation

| Symbol | Macro | Meaning |
|---|---|---|
| $\mathbb F$ | `\F` | a field (Chapters 1–8 and 12–16) |
| $\mathbb K$ | `\K` | $\mathbb R$ or $\mathbb C$ (inner products) |
| $\mathbb N=\{1,2,3,\dots\}$ | `\N` | the natural numbers start at $1$ |
| $\operatorname{span}$ | `\spn` | linear span |
| $\mathcal L(V,W)$, $\mathcal L(V)$ | `\Lin` | linear maps $V\to W$; operators on $V$ |
| $\ker T$, $\operatorname{im} T$ | `\Ker`, `\Img` | kernel and image |
| $\operatorname{rank}$, $\operatorname{nullity}$ | `\rank`, `\nullity` | dimensions of image and kernel |
| $\mathbb F^{m\times n}$ | `\Fmn{m}{n}` | $m\times n$ matrices |
| $\mathcal M(T)$ | `\mat{T}` | matrix of $T$ in given bases |
| $[v]_{\mathcal B}$ | `\coord{v}{\mathcal B}` | coordinate column of $v$ in the basis $\mathcal B$ |
| $V^*$, $V^{**}$ | `\dual{V}`, `\bidual{V}` | dual and double dual |
| $T^{\mathsf T}$, $A^{\mathsf T}$ | `T\tp` | transpose (dual map) of $T$; transpose matrix |
| $U^0$ | `\ann{U}` | annihilator of $U$ in $V^*$ |
| $T^*$, $A^*$ | | adjoint for inner products; conjugate transpose |
| $\langle u,v\rangle$ | `\inner{u}{v}` | inner product (linear in the first slot) |
| $\langle \varphi,v\rangle$ | `\pair{\varphi}{v}` | duality pairing $\varphi(v)$ |
| $\mathcal P(\mathbb F)$, $\mathcal P_m(\mathbb F)$ | `\Poly` | polynomials; of degree at most $m$ |
| $\mathbb F[t]$ | `\F[t]` | formal polynomials (Chapter 6), against the polynomial functions above |
| $m_T$, $\chi_T$ | | minimal and characteristic polynomial of $T$ |
| $E(\lambda,T)$, $G(\lambda,T)$ | `\Eig`, `\GEig` | eigenspace; generalised eigenspace |
| $\mathfrak S_n$ | `\perm` | permutations of $\{1,\dots,n\}$ |
| $\operatorname{sgn}\sigma$ | | sign of a permutation |
| $\operatorname{vol}(E)$ | | volume of $E\subseteq\mathbb R^n$ |
| $J_m(\lambda)$ | | Jordan block of size $m$ |
| $\otimes$ | `\tensor` | tensor product |
| $T^kV$, $S^kV$, $\Lambda^kV$ | `\Tens`, `\SymP`, `\Ext` | tensor, symmetric, exterior powers |
| $\operatorname{Sym}^kV$ | `\Sym^k V` | symmetric tensors, a subspace of $T^kV$ ($S^kV$ is a quotient) |
| $\mathcal S$, $\mathcal A$ | | symmetriser, antisymmetriser (with the factor $1/k!$) |
| $\operatorname{Alt}^kV$ | `\Alt^k V` | alternating tensors, a subspace of $T^kV$ |
| $\operatorname{Bil}(V)$, $\operatorname{Bil}(V\times W)$ | `\Bil` | bilinear forms |
| $(p,m,z)$ | | signature: numbers of positive, negative and zero squares |
| $\mathrm{vol}$, $\star$ | | volume element; Hodge star |
| $A^+$ | `\pinv{A}` | Moore–Penrose pseudo-inverse |

Inner products are linear in the first slot and conjugate-linear in the
second (Axler's convention; physics texts use the other one). The dual map
is written $T^{\mathsf T}$ (Axler writes $T'$), so that its matrix is the
transpose; $T^*$ is reserved for the adjoint (a star after a space
is the dual, after a map or a matrix the adjoint). Elements of $\mathbb F^n$ are
tuples, with round brackets and commas; matrices, columns and rows included,
have square brackets and no commas (`bmatrix`, `bsmallmatrix`). A vector is
not a column: it has a column in a basis. In a product with a matrix, the
letter of a vector of $\mathbb F^n$ stands for its column in the standard
basis; never write a transposed tuple. Where the textbooks use other symbols, the chapter that
introduces a notion gives the translation once.

One word per notion: kernel and image ("null space" and "column space"
only for a matrix), operator (a linear map from a space to itself), linear
map, linear form, basis of eigenvectors, "annihilates" for a polynomial with
$p(T)=0$. A second basis is $\widetilde{\mathcal B}$, never a prime.
Hyphens: non-zero, non-negative, non-degenerate, "an upper-triangular
matrix" (but "is upper triangular").

## Proofs and figures

- Proofs are written step by step. A proof longer than a few lines is cut
  into labelled steps (\emph{Step 1}, \emph{Step 2}, \dots), each saying
  what it proves before proving it. A proof by induction says what is
  being induced on and states the induction hypothesis.
- A definition or a result that can be drawn has a figure: a
  span or a direct sum, a linear map acting on a grid, a quotient, a
  projection, Gram–Schmidt, the singular value decomposition, a
  determinant as a volume, a level set of a quadratic form. Figures are drawn with
  TikZ or pgfplots in the source, and are labelled `slug:fig:...`. TikZ
  libraries are loaded in `tex/packages.tex`, never in a chapter.
- Every figure is cited in the text (`\cref`), and sits on the page of the
  text that cites it. It is placed with `\begin{figure}[H]` (package
  `float`) right after the paragraph, example or proof step that cites it,
  and `\Needspace{<n>\baselineskip}` (package `needspace`) before that
  text keeps the two together: a new page is started unless `<n>` lines
  are left on the current one. Use the hard `\Needspace`, not
  `\needspace` (with `\raggedbottom` the soft form can break a page that
  still has room). `\Needspace` goes between paragraphs, before a
  heading or before a box, never inside a box. A figure used inside a box
  (an example, a pitfall) is set there, right after the paragraph that
  cites it, with `\begin{figurehere} ... \captionof{figure}{...}
  \label{...} \end{figurehere}` (defined in `tex/style.tex`: a minipage
  glued to the paragraph before it). No other layout commands in the chapters (no
  `\vskip`/`\penalty`, no `\newpage`). After a change that moves text,
  check the pages again: figure and citing text on the same page, no page
  more than about a third empty.
- An unnumbered box, example or titled paragraph that later text cites
  gets a title and `\pagelabel{slug:box:name}` (or `slug:par:name`); it is
  cited as `` ``Title'' (p.~\pageref{...}) ``, never by its position ("the
  box after Theorem ..."). A displayed formula that is cited gets an
  equation number.

## Writing

- Explain before formalising: motivation, then definition, then result
  and proof, then a worked example with numbers.
- Clarity before elegance, in the book and its solutions: every step of a
  proof or computation is written out, including the ones a specialist
  would skip; a reader should never have to guess a detail. When a short,
  elegant argument and a longer, explicit one are both available, use the
  explicit one (the short one may follow, as a remark). Rigour is never
  traded for brevity or for readability: the explicit argument is a
  complete proof.
- A definition only defines. When a definition relies on a fact (the
  defined object is a topology, a quantity does not depend on a choice, a
  supremum is finite), the fact gets its own statement and proof, before
  the definition or right after it, and the definition refers to it.
- Every result that is stated is proved; a result that is only quoted is
  attributed.
- After a definition or a proof, say in words what it means.
- Computations are written first as an expression, then with the numbers;
  solutions restate the values they use.
- Each figure and caption stands on its own: what is needed is redrawn,
  and the caption says which earlier figure or example it relates to.
- Data of figures that are read quantitatively are computed by a script in
  `tools/`, not sketched by hand.
- Results used by the other books of the series keep stable labels, so
  that those books can cite them instead of proving them again.
- The page is not packed: short paragraphs, one idea each; a new step, a new
  case or a new line of argument starts a new paragraph; a formula that
  carries the argument is displayed. The space between paragraphs is set in
  `tex/style.tex`; no `\medskip` by hand. A longer page count is no reason to
  shorten a text.
- A prime denotes a derivative only; a second object gets another letter, an
  index or a tilde.
- "if and only if" is written out; "endpoint" is one word; British spelling
  with -ise.
- The parts of a statement are numbered (i), (ii), (iii) by default, as they
  are cited. Inside a box or a list, where `\Needspace` has no effect, a
  figure and its text go into the environment `keeptogether`.
- A proof separated from its theorem by an example or a figure says whose
  proof it is: `\begin{proof}[Proof of \cref{...}]`.
- Prose over bullet lists; lists only for genuinely parallel items.
- In a titled list, the first item starts on the line after the title.
- Nothing is copied from the textbooks: statements, proofs and exercises
  are written in our own words, exercises are referred to by number, and a
  textbook is cited where it is followed.
- LaTeX sources are wrapped at 80 columns.
