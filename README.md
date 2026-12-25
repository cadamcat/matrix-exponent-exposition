# The reported 9/4 exponent for matrix multiplication

An exposition of OpenAI's November 2026 preprint reporting that the exponent of matrix multiplication is 9/4 over every field, and of its Lean formalization: the history of upper and lower bounds, the MathDB, preprint and Lean statements and their arithmetic model compared, the lower bound in outline, the spectral prices behind the upper bound and the compression construction behind the lower bound, the exact rectangular formula, and the Lean declarations that carry each step.

[Read the article (PDF)](https://github.com/cadamcat/matrix-exponent-exposition/releases/latest/download/matrix-exponent-exposition-article.pdf) · [MathDB problem #346080](https://mathdb.com/p/346080)

- Author: Yao Xu.
- Version: v1.2.0.
- Date: 25 December 2026.

## Status

OpenAI's *The matrix multiplication exponent is nine fourths* (Theorem 1.1) states that ω = 9/4 over every field; the article also uses the companion preprints cited in its bibliography. MathDB's record of problem 346080, last edited on 7 December 2026, lists the claim as claimed solved and unverified, and our sources give no record of independent refereeing. The pinned source of [openai/math](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1/lean) has proofs of the statements `square_exponent`, `dual_exponent` and `rectangular_exponent` about the formal exponent. We read them against MathDB's formulation and the preprints, compared the formal arithmetic model with the classical one, and traced the proof bodies; we did not build the development.

This exposition is our own work and has not been peer reviewed. Our contribution is the explanation, the comparison of the MathDB, preprint and Lean statements, and the map from the preprints' argument to the Lean declarations. The mathematics is due to the authors cited. Developed with AI assistance.

## Changes in v1.2.0

- The four paragraph labels are gone; each sentence names its source, and the status of the claim is stated once, in Section 8.
- The status paragraph that interrupted the opening is now part of Section 8, dated against MathDB's record.
- Wording that would age, and the promise of a Lean build, are removed.
- Credits named in the preprints are added: OpenAI's October 2026 upper-bound preprint, and the earlier upper-bound, rectangular and lower-bound work that the preprints survey.
- Short explanations taken from the preprints now open the lower-bound outline, the spectral geometry, the compression construction and the bound for testing many lists.
- This README now says that the compression construction belongs to the lower bound.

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
