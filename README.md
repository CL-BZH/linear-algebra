# Linear and Multilinear Algebra

A course in linear and multilinear algebra, from vector spaces and linear
maps to the Jordan form, the spectral theorems, the singular value
decomposition, bilinear forms, tensor products and the exterior algebra,
written to be read alongside two textbooks:

- **Axler**, *Linear Algebra Done Right* (4th edition, Springer, 2024) —
  the theory of operators on finite-dimensional spaces, with determinants
  postponed to the end; open access, no solutions;
- **Johnston**, *Advanced Linear and Matrix Algebra* (Springer, 2021) — the
  matrix decompositions (Schur, spectral, singular value, Jordan) and an
  introduction to tensors, with solutions to selected exercises.

Roman, *Advanced Linear Algebra*, is the reference for quotients,
duality, bilinear forms and tensor products over an arbitrary field;
Greub, *Multilinear Algebra*, for the tensor, symmetric and exterior
algebras; Loehr, *Advanced Linear Algebra*, for universal mapping
properties.

The repository holds the same kinds of documents as the other books of
the series.

- **The book** (`book/`) explains each topic once, with step-by-step
  proofs and a figure for every result that has a picture. Each chapter
  ends with a box giving the matching sections of the textbooks, and with
  exercises; the solutions are in a separate volume.
- **The reading guides** (`guides/`, in progress), one to Axler and one to
  Johnston. A guide does not explain the theory again. For each chapter of
  its textbook it says where the material is in the book, what the author
  does differently and what to watch for, and it deals with the textbook's
  exercises.
- **The Essentials** (`book/essentials.tex`), a revision volume: for each
  chapter of the book, the definitions, statements, methods, proofs worth
  knowing, classic examples, pitfalls and typical exercises, ranked by
  stars (0 to 3), without the full proofs. Every box can be read on its
  own; its corner gives the number and page of the result in the book.

**Prerequisites.** The language of sets and functions and the real numbers
([*Real Analysis*](https://github.com/CL-BZH/real-analysis), Appendix A
and Chapter 1), and the complex numbers
([*Complex Analysis*](https://github.com/CL-BZH/complex-analysis),
Section 1.1). No earlier course in linear algebra is
assumed. [*Advanced Calculus for Machine
Learning*](https://github.com/CL-BZH/advanced-calculus-for-ml) and
[*Functional Analysis*](https://github.com/CL-BZH/functional-analysis)
build on this book.

**Status: in progress.** The status column below says, for each chapter,
whether it is *planned* (a plan of its contents is printed in its place),
*drafted* (written, not yet checked) or *reviewed* (checked by the
author). `PLAN.md` records the plan of the book and the state of the work.

The PDFs are rebuilt by GitHub Actions on every push to `main`:

- [the book](https://github.com/CL-BZH/linear-algebra/releases/download/latest/Linear_Algebra.pdf)
- [solutions to the exercises](https://github.com/CL-BZH/linear-algebra/releases/download/latest/Linear_Algebra_Solutions.pdf)
- [the Essentials](https://github.com/CL-BZH/linear-algebra/releases/download/latest/Linear_Algebra_Essentials.pdf) (revision volume)
- [reading guide to Axler](https://github.com/CL-BZH/linear-algebra/releases/download/latest/Guide_Axler.pdf)
- [reading guide to Johnston](https://github.com/CL-BZH/linear-algebra/releases/download/latest/Guide_Johnston.pdf)

## Contents and concordance

Sections of Axler and of Johnston, and chapters of Roman and Greub. A
dash means that the textbook does not treat the topic.

| | Chapter | Status | Axler | Johnston | Roman | Greub |
|---|---|---|---|---|---|---|
| 1 | Vector Spaces | drafted | 1A–1C | 1.1 | 1 | — |
| 2 | Bases and Dimension | drafted | 2A–2C | 1.1–1.2 | 1 | — |
| 3 | Linear Maps and Matrices | drafted | 3A–3D | 1.2–1.3 | 2 | — |
| 4 | Quotients and Duality | drafted | 3E–3F | 1.3, 1.B | 3 | — |
| 5 | Determinants | drafted | 9B–9C | — | — | 5 |
| 6 | Eigenvalues and the Minimal Polynomial | drafted | 4, 5A–5B | — | 7–8 | — |
| 7 | Triangular and Diagonal Forms | drafted | 5C–5E | 2.1 | 8 | — |
| 8 | The Jordan Form | drafted | 8A–8D | 2.4 | 7 | — |
| 9 | Inner Product Spaces | drafted | 6A–6C | 1.4, 1.C, 1.D | 9 | — |
| 10 | Operators on Inner Product Spaces | drafted | 7A–7D | 2.1–2.2, 2.B | 10 | — |
| 11 | The Singular Value Decomposition | drafted | 7E–7F | 2.3, 2.C | 17 | — |
| 12 | Bilinear and Quadratic Forms | drafted | 9A | 2.A | 11 | — |
| 13 | Tensor Products | drafted | 9D | 3.1–3.3 | 14 | 1 |
| 14 | The Tensor Algebra | drafted | — | 3.2, 3.B | 14 | 3–4, 9 |
| 15 | The Exterior Algebra | drafted | 9B–9C | 3.3 | — | 5–6 |
| 16 | Tensors in Coordinates | drafted | — | 3.1, 3.A | — | — |

## Layout

```
book/main.tex            the book            book/chapters/NN-slug.tex
book/solutions.tex       the solutions       book/solutions/NN-slug.tex
book/essentials.tex      the Essentials      book/essentials/NN-slug.tex
book/figures/            figure data written by the scripts in tools/
tex/                     packages and style shared by all documents
tools/                   scripts that compute the data of figures
STYLE.md                 conventions (environments, notation, writing)
PLAN.md                  plan of the book and state of the work
```

Build with `make` in `book/` (`make solutions` for the solutions volume,
`make essentials` for the Essentials; both read their numbers from
`book/main.aux`), or `latexmk -pdf main.tex`. The figure data in
`book/figures/` are produced by the scripts in `tools/` (for instance
`python3 tools/pca_data.py`, run from the repository root, with numpy)
and committed; CI checks that they are up to date.

## Conventions

See `STYLE.md`. In short: every result is proved, proofs are cut into
labelled steps, a definition only defines, and every result that has a
picture has a figure.

## License

MIT, see `LICENSE`.
