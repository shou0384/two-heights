# A product bound for the heights of two multiplicatively independent algebraic numbers

**shou** · Preprint · 14 December 2026

[Read the paper (PDF)](TwoHeights.pdf) · [LaTeX source](TwoHeights.tex) · [Citation](CITATION.cff)

## Main results

Let $h$ denote the absolute logarithmic Weil height. For multiplicatively independent algebraic numbers $\alpha,\beta$, put $d=[\mathbb{Q}(\alpha,\beta):\mathbb{Q}]$. For all sufficiently large $d$, Theorem A gives

$$
d\, h(\alpha)h(\beta) \gg \left(\frac{\log\log d}{\log d}\right)^8.
$$

The estimate is uniform in the ratio of the two heights.

Let $C$ be a non-torsion curve in the two-dimensional algebraic torus, irreducible over $\mathbb{Q}$, with total degree $\omega$ and partial degrees $u,w$. For every non-torsion algebraic point $(\alpha,\beta)$ on $C$ and all sufficiently large $\omega$, Theorem B gives

$$
u\,h(\alpha)+w\,h(\beta) \gg \left(\frac{\log\log \omega}{\log \omega}\right)^5.
$$

This includes points with multiplicatively dependent coordinates. Both estimates have absolute implied constants and thresholds.

## Reading the proof

Sections 2–4 construct auxiliary polynomials. Section 5 shows how shifted Taylor expansions reduce the cost of differentiation in an interpolation determinant. Section 6 proves Theorem A and explains the exponent 8. Section 7 deduces Theorem B.

## Acknowledgment

The AI model GPT-6.3 Astra (OpenAI), used through Codex, played the central role in developing the proofs in this paper. The author, shou, directed the research and used ChatGPT Pro, Claude Code and Gemini to check the arguments and references. GPT-6.3 Astra wrote the manuscript and revised it in light of these checks.

This preprint has not undergone independent peer review or formal verification.

## Rebuilding and reuse

The source includes the bibliography. To compile it with Tectonic and its standard TeX bundle, run `tectonic --untrusted TwoHeights.tex`.

The paper and its source are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
