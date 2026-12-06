# Reading guides

One guide per main textbook. A guide follows its textbook chapter by chapter
and does not explain the theory again (that is the job of the book in
`book/`). For each chapter it gives:

1. **Where it is in the book** — a table matching sections to chapters and
   results of the book;
2. **What the author does differently** — definitions, proof strategies,
   notation, order of results;
3. **Points to watch** — conventions, misprints, missing hypotheses;
4. **Exercises** — each exercise restated in our own words and referred to
   by its number in the textbook.

| Guide | Textbook | Exercises | Status |
| --- | --- | --- | --- |
| `axler/` | Sheldon Axler, *Linear Algebra Done Right*, 4th edition, Springer, 2024 | Axler gives no solutions; the guide solves every exercise in full | complete (Chapters 1--9) |
| `johnston/` | Nathaniel Johnston, *Advanced Linear and Matrix Algebra*, Springer, 2021 | Johnston solves the starred exercises in his Appendix C; the guide lists them and solves all the others | complete (Chapters 1--3) |

A guide reads the chapter and result numbers of the book from
`book/main.aux`; its Makefile builds the book first.
