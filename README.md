# Sharp L^p–L^2 Fourier restriction estimates for smooth surfaces of finite type in R³

**Ziming Wang** · Beijing University of Posts and Telecommunications · [ORCID](https://orcid.org/0009-0006-0071-3395)

Zenodo preprint · First posted 21 December 2026 · [Zenodo DOI 10.5281/zenodo.25472510](https://doi.org/10.5281/zenodo.25472510)

[Paper website](https://wzm924.github.io/fourier-restriction-finite-type-surfaces/) · [PDF](main.pdf) · [LaTeX source](main.tex) · [BibTeX](citation.bib) · [Citation](CITATION.cff)

The PDF matches the Zenodo deposit.

## Research question

Does the restriction height alone determine the sharp local Lᵖ to L² Fourier restriction range for smooth finite-type surfaces in ℝ³, even under flat perturbations?

## Main results

**[Theorem 1.1, p. 3](https://wzm924.github.io/fourier-restriction-finite-type-surfaces/main.pdf#page=3)**  
For a smooth density positive at the base point, local restriction holds exactly when p′ ≥ 2(1 + hʳ), where hʳ is the restriction height. The endpoint holds without the factorization hypothesis known as Condition (R).

**[Corollary 1.2, p. 3](https://wzm924.github.io/fourier-restriction-finite-type-surfaces/main.pdf#page=3)**  
For integers m, n ≥ 2, adding any smooth perturbation flat at the origin to (y − uᵐ)ⁿ preserves the sharp L² extension range q ≥ max{2 + 2mn/(m + 1), 2n}.

**[Proposition 3.2, p. 10](https://wzm924.github.io/fourier-restriction-finite-type-surfaces/main.pdf#page=10)**  
For the phase (y − u²)², the L² extension estimate at q = 14/3 on |u| ≤ 1 and |y − u²| ≤ 1/2 is uniform under sufficiently small C⁴ perturbations on (−3, 3) × (−10, 10).

## 中文导读

**在三维空间的光滑有限型曲面上，去掉 Ikromov 与 Müller 的条件 (R) 后，局部傅里叶限制估计的临界指数是否仍然成立？**

成立。对基点处为正、支撑在充分小邻域内的非负光滑密度，Lᵖ 到曲面 L² 的限制估计等价于 p′ ≥ 2(1+hʳ)，其中 hʳ 是限制高度。这也回答了 Müller 的问题 8，在原点处消失到任意阶的光滑扰动保留模型 (y−uᵐ)ⁿ（整数 m,n ≥ 2）的最优范围，包括端点。

## Subject areas

Fourier restriction, Finite-type surfaces, Newton polyhedra, Flat perturbations, Endpoint estimates. MSC 2020 · 42B10, 42B20.

## Build the manuscript

The bibliography is included in the source. From the repository root, compile into a separate directory to preserve the distributed PDF.

~~~sh
mkdir build
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
~~~

To verify the distributed manuscript and source on systems with GNU coreutils, run `sha256sum -c SHA256SUMS.txt`. The original Zenodo deposit is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Other preprints by the author

- [Sharp local and global Hausdorff–Young inequalities on Lie groups](https://wzm924.github.io/sharp-hausdorff-young-lie-groups/)
- [Spherical maximal functions at the logarithmic covering threshold](https://wzm924.github.io/spherical-maximal-log-threshold/)
