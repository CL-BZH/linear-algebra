# Plan of the book

## Sources and their roles

- **Axler**, *Linear Algebra Done Right*, 4e — main textbook, with a
  reading guide. Operators first, determinants last.
- **Johnston**, *Advanced Linear and Matrix Algebra* — second textbook,
  with a reading guide. Matrix decompositions, Kronecker products,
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
  quadratic forms.

## Chapters

| # | slug | file |
|---|---|---|
| 1 | vector-spaces | 01-vector-spaces |
| 2 | dimension | 02-dimension |
| 3 | linear-maps | 03-linear-maps |
| 4 | duality | 04-quotients-duality |
| 5 | determinants | 05-determinants |
| 6 | eigen | 06-eigenvalues |
| 7 | triangular | 07-triangular-diagonal |
| 8 | jordan | 08-jordan |
| 9 | inner | 09-inner-products |
| 10 | normal | 10-normal-operators |
| 11 | svd | 11-svd |
| 12 | forms | 12-bilinear-forms |
| 13 | tensor | 13-tensor-products |
| 14 | tensor-algebra | 14-tensor-algebra |
| 15 | exterior | 15-exterior-algebra |
| 16 | computation | 16-tensor-computation |
