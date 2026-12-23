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
- `guides/johnston`: complete, Chapters 1--3 (1.1--3.C). For each
  section: list the starred exercises (solved in Johnston's Appendix C)
  and solve the others. Exercise texts: pdftotext of the PDF in
  `~/la/Linear_Algebra_and_Matrix/` (PDF page = book page + 14).

## After the chapters

1. Reading guides to Axler and Johnston: done (CI builds both).
2. The full pass: figures, proofs split into steps, a stricter review by
   fresh reviewers, fixes. Done: figures (Fig. 15.1 redrawn with the
   three projections; new Fig. 10.2 polar decomposition, data from
   `tools/polar_data.py`; new Fig. 16.2 CP decomposition) and proofs in
   steps (lemma on divisors of a split polynomial, now in Ch. 6). Review
   done (four Fable reviewers, Ch. 1--4, 5--8, 9--12, 13--16 with
   solutions; 212 findings), all findings fixed.
3. Cross-book: done; re-checked after the reader's pass (no result of
   this book was renumbered; several figures were, and no
   other book cites a figure or an equation of this one). Results cited
   by number from the other books:
   - Advanced Calculus for ML: Ch. 1--4, 9, 13--15, Thm 3.10, Def. 4.21,
     10.1, Thms 10.6, 10.8, 10.16, 11.2, 11.11;
   - Functional Analysis: Ch. 1--4, Thms 7.5, 10.6, 10.8, 10.11, 10.13,
     11.2;
   - Complex Analysis: Cor. 3.12;
   - Measure Theory: Def. 3.37, Cor. 3.44, Cor. 5.14;
   - Differential Geometry: Ch. 4, 5, 8--10, 15, Thm 5.17, Def. 5.24,
     Lemma 5.25, Section 8.5, Lemma 8.19, Thms 10.8, 11.2, Prop. 11.3,
     Def. 15.2, Thm 15.4, Prop. 15.7;
   - Probability: Ch. 9--11, Thms 3.10, 3.34, Cor. 8.5, Prop. 9.19,
     Prop. 10.2, Thms 10.8, 10.11, 10.13, Def. 11.8, Thm 11.9.

   Re-check these numbers after any change that renumbers Ch. 3--5, 7--11
   or 15.

## Promises made in written chapters (to keep)

- Ch. 1, Ex. polynomials: Ch. 6 treats polynomials as formal expressions
  (the function point of view fails over finite fields). Done in Ch. 2:
  dimension:lem:roots (coefficients determined by the function over an
  infinite field), dim_R C = 2, P(F) infinite-dimensional.
- Ch. 2, Rem. cardinal: from Ch. 4 on, infinite-dimensional spaces are
  only examples (but Ch. 4 duality should say V* is bigger than V for
  infinite dimension, as an example).
