# General Relativity: Formalized Notes & Symbolic Computations (`xAct`)

A self-contained collection of formalized lecture notes, analytical coursework, and symbolic tensor-algebra notebooks in **General Relativity and Gravitation**. The materials originated from a university course on Gravitation and were subsequently revised, completed, and typeset in LaTeX, complemented by explicit symbolic computations in **Mathematica** using the **`xAct`** suite.

> **Language note:** The lecture notes and coursework report are written in **Spanish** and typeset in LaTeX.

## Repository Structure

* `notes/` — Formalized lecture notes covering differential geometry, Einstein's field equations, cosmology, black hole spacetimes, and linearized gravity (compiled PDFs and LaTeX source files).
* `coursework/` — Written analytical assignment computing the geometric and curvature structure of a spacetime metric.
* `notebooks/` — Symbolic computation notebooks implemented in **Mathematica** with **`xAct`** (`xTensor` / `xCoba`), provided both as `.nb` source files and `.pdf` exports for direct viewing on GitHub.

## Contents

### 1. Lecture Notes

| Part | Topic | Key Concepts | Document |
| :-: | :--- | :--- | :---: |
| **01** | **Differential Geometry for General Relativity** | Smooth manifolds, tangent/cotangent spaces, tensor fields and densities, exterior and Lie derivatives, covariant derivative, torsion, Riemann curvature, Levi-Civita connection, geodesics, geodesic deviation, and Killing vectors. | [PDF (ES)](./notes/pdf/01_geometria_diferencial.pdf) |
| **02** | **Einstein's Equations, Field-Theory Approach, FLRW & Schwarzschild** | Einstein–Hilbert action, Palatini identity, Newtonian limit, spin-2 graviton & Fierz–Pauli action, gravity as an EFT, diffeomorphism invariance and Bianchi identities, maximally symmetric spacetimes, FLRW cosmology, Birkhoff's theorem, Schwarzschild geodesics, and classical tests. | [PDF (ES)](./notes/pdf/02_ecuaciones_einstein_flrw_schwarzschild.pdf) |
| **03** | **Linearized Gravity and Gravitational Waves** | Linearized Einstein equations on Minkowski, Hamiltonian/momentum constraints, linearized gauge invariance, harmonic/Lorenz gauge, trace-reversed perturbation, TT gauge, $+$ and $\times$ polarizations, and geodesic deviation. | [PDF (ES)](./notes/pdf/03_ondas_gravitacionales.pdf) |

### 2. Coursework & Symbolic Computations (`Mathematica` / `xAct`)

Both the written report and the symbolic notebook carry out a complete geometric analysis of a spacetime metric, including:
* Computation of the **Levi-Civita connection** (Christoffel symbols $\Gamma^\alpha_{\mu\nu}$).
* Explicit evaluation of the **Riemann curvature tensor** ($R^\alpha{}_{\beta\mu\nu}$), **Ricci tensor** ($R_{\mu\nu}$), **Ricci scalar** ($R$), and **Einstein tensor** ($G_{\mu\nu}$).
* Derivation and analysis of the **geodesic equations** (and associated symmetries / conserved quantities).

| Item | Description | Files |
| :--- | :--- | :---: |
| **Coursework Assignment** | Complete analytical derivation of the connection, curvature tensors, and geodesic equations for the studied spacetime metric. | [PDF (ES)](./coursework/entrega_gravitacion.pdf) |
| **Symbolic Tensor Verification (`xAct`)** | Automated computation and cross-check of Christoffel symbols, Riemann/Ricci/Einstein tensors, curvature invariants, and geodesic equations using `xAct` (`xTensor` / `xCoba`). | [`.nb`](./notebooks/metric_analysis.nb) · [`.pdf`](./notebooks/metric_analysis.pdf) |

## Requirements (for `.nb` files)

To execute the symbolic notebooks locally:
* **Wolfram Mathematica**
* **`xAct` bundle** (`xTensor` and `xCoba`), available at [xact.es](http://www.xact.es/).

## References

The notes follow standard graduate-level treatments of General Relativity, including Carroll (*Spacetime and Geometry*), Wald (*General Relativity*), Misner–Thorne–Wheeler (*Gravitation*), Weinberg (*Gravitation and Cosmology*), and Maggiore (*Gravitational Waves*).
