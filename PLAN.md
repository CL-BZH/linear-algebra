# Plan of the book and state of the work

This file lets the writing resume where it stopped. Update it with every
commit that changes the state of a chapter.

## Sources and their roles

- **Axler**, *Linear Algebra Done Right*, 4e — main textbook; reading guide
  planned. Operators first, determinants last.
- **Johnston**, *Advanced Linear and Matrix Algebra* — second textbook;
  reading guide planned. Matrix decompositions, Kronecker products,
  tensors.
- **Roman** (Ch. 1–3, 7–11, 14, 17), **Greub** (Ch. 1, 3–5, 9), **Loehr**
  (Ch. 13–14, 19–20) — references for arbitrary fields, duality, forms,
  tensor products and universal properties.
- **Weintraub** (canonical forms), **Woerdeman** (Ch. 6, constructions),
  **Le Stum** (bilinear algebra), Strang, *The fundamental theorem of
  linear algebra* (four subspaces) — occasional references.

Nothing is copied: statements, proofs, examples and exercises are our own.

## Design decisions

- Parts I–II and Chapters 12–16 work over an arbitrary field `\F`; the
  inner-product chapters (9–11) over `\K` = R or C. Characteristic 2 is
  flagged where it matters (alternating vs antisymmetric, symmetric
  forms and quadratic forms).
- Dual space `V^*`, dual map `T\tp` (Axler: `T'`), adjoint `T^*`.
- Eigenvalues come from the minimal polynomial (Axler's route), without
  determinants; Chapter 5 introduces determinants through alternating
  forms, so that the characteristic polynomial is available in Chapter 6
  as a second description, and Chapter 15 revisits them with exterior
  powers.
- Tensor products are defined by their universal property, then
  constructed (free vector space modulo relations, Chapter 4 quotients);
  the finite-dimensional model `V^*\otimes W = L(V,W)` is given too.
- Machine-learning boxes: least squares, PCA, low-rank approximation,
  attention as bilinear forms, einsum, tensor decompositions, Hessians as
  quadratic forms. Advanced Calculus for ML (Ch. on duality, inner
  products, spectral/SVD, multilinear algebra) should later cite this
  book; Functional Analysis too, for finite-dimensional facts.

## Chapters

| # | slug | file | state |
|---|---|---|---|
| 1 | vector-spaces | 01-vector-spaces | drafted |
| 2 | dimension | 02-dimension | drafted |
| 3 | linear-maps | 03-linear-maps | drafted |
| 4 | duality | 04-quotients-duality | drafted |
| 5 | determinants | 05-determinants | drafted |
| 6 | eigen | 06-eigenvalues | drafted |
| 7 | triangular | 07-triangular-diagonal | drafted |
| 8 | jordan | 08-jordan | drafted |
| 9 | inner | 09-inner-products | drafted |
| 10 | normal | 10-normal-operators | drafted |
| 11 | svd | 11-svd | drafted |
| 12 | forms | 12-bilinear-forms | drafted |
| 13 | tensor | 13-tensor-products | drafted |
| 14 | tensor-algebra | 14-tensor-algebra | drafted |
| 15 | exterior | 15-exterior-algebra | drafted |
| 16 | computation | 16-tensor-computation | drafted |

A planned chapter prints its planned contents (environment
`chapterplan`). When a chapter is written: replace the stub, write its
solutions file, update the status in `README.md` and here.

## State (all 16 chapters drafted)

Every chapter and its solutions are written (status *drafted*); the book
builds without warnings. Known weak spots to look at in the full pass:
Fig. 15.1 (bivector) is cramped; Ch. 16 quotes several results
(rank over R vs C, NP-hardness, Kruskal, HOSVD error bound) with
references instead of proofs; Ch. 5 quotes the volume theorem (proved in
Advanced Calculus for ML); Ch. 6 quotes the fundamental theorem of
algebra (proved in Complex Analysis).

## Guides

- `guides/axler`: complete, Chapters 1--9 (every exercise of 1A--9D solved). Exercise texts are in Axler's open-access PDF; the solutions
  restate each exercise in our words.
- `guides/johnston`: in progress, by section (1.1, 1.2, ..., 3.C).
  Chapters 1--2 done (1.1--1.5, 1.A--1.D, 2.1--2.5, 2.A--2.D). Next: 3.1
  (PDF p.331), then 3.2 (353), 3.3 (369), 3.4 (371), 3.A (388), 3.B (405),
  3.C (425). For each
  section: list the starred exercises (solved in Johnston's Appendix C)
  and solve the others. Exercise texts: pdftotext of the PDF in
  `~/la/Linear_Algebra_and_Matrix/` (PDF page = book page + 14).

## After the chapters

1. Reading guides to Axler and Johnston (`guides/axler`, `guides/johnston`,
   same structure as in the other repositories of the series; CI steps
   to add).
2. The full pass: figures, proofs split into steps, a stricter review by
   fresh reviewers, fixes.
3. Cross-book: let Advanced Calculus for ML and Functional Analysis cite
   this book.

## Promises made in written chapters (to keep)

- Ch. 1, Ex. polynomials: Ch. 6 treats polynomials as formal expressions
  (the function point of view fails over finite fields). Done in Ch. 2:
  dimension:lem:roots (coefficients determined by the function over an
  infinite field), dim_R C = 2, P(F) infinite-dimensional.
- Ch. 2, Rem. cardinal: from Ch. 4 on, infinite-dimensional spaces are
  only examples (but Ch. 4 duality should say V* is bigger than V for
  infinite dimension, as an example).
