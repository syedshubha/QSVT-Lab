# QSVT Lab

An interactive Quantum Singular Value Transformation laboratory by Syed Emad Uddin Shubha. Enter a real 2×2, 2×3, 3×2, or 3×3 matrix and a polynomial. The lab computes the singular value decomposition, constructs a unitary block encoding, fits single-qubit quantum signal processing phases, and displays the target singular-value transformation and numerical checks. [Open the deployed lab](https://syedshubha.com/qsvt/).

## Run locally

From the repository root, run `python3 -m http.server 8000`, then open [localhost:8000](http://localhost:8000/). No build step or packages are required. MathJax 3.2.2 and the optional web fonts load from the same public CDNs used by the deployed page.

[`index.html`](index.html) contains the same application interface, styles, and numerical code as the deployed lab. This standalone copy keeps stage links local and sends portfolio navigation to the main site. The shared portfolio search is part of the main site.

## What the lab computes

The scalar phase fit targets the full complex upper-left entry of the QSP product. Its sampled checks measure the error of a numerical candidate. The displayed matrix transformation is computed from the singular value decomposition, and the verification panel checks the SVD and unitary dilation numerically.

## License

See the [MIT License](LICENSE).
