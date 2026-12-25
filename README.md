# General Relativity: Formalized Notes & Symbolic Computations (`xAct`)

A self-contained collection of formalized lecture notes, analytical coursework, and symbolic tensor-algebra notebooks in **General Relativity and Gravitation**. The materials originated from a university course on Gravitation and were subsequently revised, completed, and typeset in LaTeX, complemented by explicit symbolic computations in **Mathematica** using the **`xAct`** suite.

> **Language note:** The lecture notes are written in **Spanish** and typeset in LaTeX.

## Lecture Notes

| Part | Topic | Key Concepts | Document |
| :-: | :--- | :--- | :---: |
| **01** | **Differential Geometry for General Relativity** | Smooth manifolds, tangent/cotangent spaces, tensor fields and densities, exterior and Lie derivatives, covariant derivative, torsion, Riemann curvature, Levi-Civita connection, geodesics, geodesic deviation, and Killing vectors. | [PDF (ES)](./Geometría_Diferencial.pdf) |
| **02** | **Einstein's Equations, Field-Theory Approach, FLRW & Schwarzschild** | Einstein–Hilbert action, Palatini identity, Newtonian limit, spin-2 graviton & Fierz–Pauli action, gravity as an EFT, diffeomorphism invariance and Bianchi identities, maximally symmetric spacetimes, FLRW cosmology, Birkhoff's theorem, Schwarzschild geodesics, and classical tests. | [PDF (ES)](./Ecuaciones_de_Einstein.pdf) |
| **03** | **Linearized Gravity and Gravitational Waves** | Linearized Einstein equations on Minkowski, Hamiltonian/momentum constraints, linearized gauge invariance, harmonic/Lorenz gauge, trace-reversed perturbation, TT gauge, $+$ and $\times$ polarizations, and geodesic deviation. | [PDF (ES)](./Ondas_Gravitacionales.pdf) |

<!--
## Coursework & Symbolic Computations (`Mathematica` / `xAct`)

Both the written report and the symbolic notebook carry out a complete geometric analysis of a spacetime metric, including the Levi-Civita connection ($\Gamma^\alpha_{\mu\nu}$), curvature tensors ($R^\alpha{}_{\beta\mu\nu}$, $R_{\mu\nu}$, $R$, $G_{\mu\nu}$), and geodesic equations.

| Item | Description | Files |
| :--- | :--- | :---: |
| **Coursework Assignment** | Complete analytical derivation of the connection, curvature tensors, and geodesic equations for the studied spacetime metric. | [PDF (ES)](./entrega_gravitacion.pdf) |
| **Symbolic Tensor Verification (`xAct`)** | Automated computation and cross-check of Christoffel symbols, Riemann/Ricci/Einstein tensors, curvature invariants, and geodesic equations using `xAct` (`xTensor` / `xCoba`). | [`.nb`](./metric_analysis.nb) · [`.pdf`](./metric_analysis.pdf) |
-->

## Requirements (for `.nb` files)

To execute the symbolic notebooks locally:
* **Wolfram Mathematica**
* **`xAct` bundle** (`xTensor` and `xCoba`), available at [xact.es](http://www.xact.es/).

## References

The notes follow standard graduate-level treatments of General Relativity, including Carroll (*Spacetime and Geometry*), Wald (*General Relativity*), Misner–Thorne–Wheeler (*Gravitation*), Weinberg (*Gravitation and Cosmology*), Schutz (*A First Course in General Relativity*), and Maggiore (*Gravitational Waves*).nberg (*Gravitation and Cosmology*), and Maggiore (*Gravitational Waves*).
