# QSVT Lab

Quantum singular value transformation (QSVT) applies a polynomial to the singular values of a matrix encoded in a unitary. This browser lab lets you follow that construction on small examples. Edit a real matrix, inspect its unitary block encoding, and see how a sequence of phases produces a polynomial response.

[Open the interactive lab](https://syedshubha.com/qsvt/)

## Run locally

Clone the repository and serve it from a local HTTP server.

```sh
git clone https://github.com/syedshubha/QSVT-Lab.git
cd QSVT-Lab
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000/). The application runs entirely in the browser, with no build step or package installation. Python serves the static files. The page loads MathJax 3.2.2 and web fonts from public CDNs.

## Try a worked example

1. Set both matrix dimensions to `2` and enter `[[0.8, 0], [0, 0.4]]`. The singular values are `0.8` and `0.4`. The block encoding normalizes them to `1` and `0.5`.
2. Select **Chebyshev T₃** and click **Compute / Recompute**. The preset phase sequence gives the response $P(x)=4x^3-3x$. At the two normalized inputs it gives `1` and `−1`.
3. In **Stage IV**, the SVD-based target is `diag(1, −1)`. In **Numerical Verification**, check the orthogonality of the singular-vector matrices and the unitarity of the dilation.

For a rectangular example, change the dimensions to `3 × 2` and select **Rank-deficient**. This shows how the dilation and target handle a zero singular direction. Custom polynomial coefficients are entered from the constant term upward. For example, `0,-3,0,4` specifies the same Chebyshev polynomial.

## What the calculations establish

| Stage | What you can inspect |
| --- | --- |
| Singular value decomposition | The factors $U$, $\Sigma$, and $V^\dagger$ for a real matrix with two or three rows and columns. |
| Block encoding | A unitary dilation whose upper-left block is $A/\alpha$. The lab uses $\alpha=\lVert A\rVert_2$ for nonzero $A$ and $\alpha=1$ for the zero matrix. |
| Quantum signal processing (QSP) | A scalar phase sequence targeting the full complex upper-left entry of the QSP product. Feasibility diagnostics and phase-fit error are reported separately. |
| Singular value transformation | The target matrix computed directly from the SVD. Odd polynomials map right singular directions to left singular directions. Even polynomials act in the right singular space, including the input kernel. |

The optimizer is a teaching demonstration and can fail to find phases for a feasible polynomial. Its validation checks the complex response on a 257-point grid, including both endpoints. A finite grid measures approximation error at those points. A global guarantee requires an analytic argument. The SVD-based matrix remains a target calculation even if the phase fit fails. Assembling and verifying the lifted QSVT circuit is outside the lab's scope.

## Source and reference

[`index.html`](index.html) contains the interface, styles, and numerical routines. The standalone copy keeps stage links local and points portfolio links back to the live site.

For the mathematical construction and exact QSP realizability conditions, see Gilyén, Su, Low, and Wiebe, [*Quantum Singular Value Transformation and Beyond*](https://arxiv.org/abs/1806.01838), STOC 2019.

Developed by [Syed Emad Uddin Shubha](https://syedshubha.com/). Released under the [MIT License](LICENSE).
