# The reported 9/4 exponent for matrix multiplication

An exposition of OpenAI's November 2026 preprint reporting that the exponent of matrix multiplication is 9/4 over every field, and of its Lean formalization: the history of upper and lower bounds, the MathDB, preprint and Lean statements and their arithmetic model compared, the lower bound in outline, the spectral and compression construction behind the upper bound, the exact rectangular formula, and the Lean declarations that carry each step.

[Read the article (PDF)](https://github.com/cadamcat/matrix-exponent-exposition/releases/latest/download/matrix-exponent-exposition-article.pdf) · [MathDB problem #346080](https://mathdb.com/p/346080)

- Author: Yao Xu.
- Version: v1.0.0.
- Date: 14 December 2026.

## Status of each part

- **Preprint claim:** OpenAI's *The matrix multiplication exponent is nine fourths* (Theorem 1.1) gives ω = 9/4 over every field; the article also uses the companion preprints cited in its bibliography.
- **Lean:** the statements `square_exponent`, `dual_exponent` and `rectangular_exponent` about the formal exponent are proved in the pinned source of [openai/math](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1/lean). We read the statements against MathDB's formulation and the preprints, compared the formal arithmetic model with the classical one, and traced the proof bodies; we have **not yet rebuilt** the development. A later version will report our build.
- **Not established here:** independent refereeing of the preprints.

Every paragraph of the article carries one of four labels: **Classical** (established literature, cited), **Paper claim** (asserted in a cited preprint, with section and page), **Proved in the Lean source** (a declaration with a proof body in the pinned Lean source, checked by reading the source; we have not yet rebuilt it), and **Interpretation** (our explanation or comparison).

This exposition is our own work and has not been peer reviewed. Our contribution is the explanation, the comparison of the MathDB, preprint and Lean statements, and the map from the preprints' argument to the Lean declarations. The mathematics is due to the authors cited. Developed with AI assistance.

## Sources

- OpenAI, the September and November 2026 preprints cited in the article's bibliography, published with the Lean source in [openai/math](https://github.com/openai/math) (commit `0a7d702ba75db81ba09de7600adeefcd637588c1`).
- The Lean citations refer to that commit (Lean v4.34.1, Mathlib `d13f23b723b8a846827a245b89c10fc7d3f11612`).

## Build

```bash
cd article
latexmk -xelatex main.tex
```

## Licences

- Article text and figures: [CC BY 4.0](LICENSE-CC-BY-4.0.txt).
- Third-party material keeps its rights: the article quotes verbatim the Lean statements in `article/lean-statements.txt` and short declaration headers in the text. See [THIRD_PARTY.md](THIRD_PARTY.md).
