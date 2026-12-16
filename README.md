# PHB 228: Statistical Computing

Homework solutions for PHB 228 (Statistical Computing), UC San Diego, Spring 2026. Each assignment is a Quarto document with its rendered PDF.

| Assignment | Topics | Files |
|---|---|---|
| Homework 1 | Vectorization, data structures, functional programming, matrix algebra, optimization, simulation, bootstrap | [`hw1.qmd`](hw1.qmd), [`hw1.pdf`](hw1.pdf), prompt in [`hw1_assignment-1.md`](hw1_assignment-1.md) |
| Homework 2 | Linear and generalized linear models, diagnostics, logistic regression | [`hw2.qmd`](hw2.qmd), [`hw2.pdf`](hw2.pdf) |

## Reproducing

Requires R (4.4 or later) and Quarto, with the `tidyverse`, `bench`, `palmerpenguins` and `purrr` packages.

```bash
quarto render hw1.qmd
quarto render hw2.qmd
```
