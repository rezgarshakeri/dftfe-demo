# dftfe-demo

Small, self-contained Julia notebooks on real-space finite-element density functional theory (DFT), in 1D and 2D.
Each one builds the method from scratch (finite elements, Kohn–Sham equations, self-consistency) and checks it
against exact results, so you can see every step that a production code like
[DFT-FE](https://github.com/dftfeDevelopers/dftfe) does in 3D.

All notebooks are saved **with outputs**, so you can read them on GitHub without running anything.

## Notebooks

| notebook | topic | run time |
|---|---|---|
| [AllElectron1D](notebooks/AllElectron1D.ipynb) | All-electron DFT in 1D, from the exact many-body ground state to k-points: Kohn–Sham equations, finite elements, SCF and mixing, molecules (H₂, H₄, LiH), forces, Bloch states and k-point sampling, the overlap matrix, Chebyshev-filtered subspace iteration, a map to DFT-FE's input parameters, and inverse DFT (the exact Kohn–Sham potential from an exact density). | ~7 min |
| [MagneticDot2D](notebooks/MagneticDot2D.ipynb) | A 2D quantum dot in a perpendicular magnetic field: Fock–Darwin levels, exact two-electron energies, spin-DFT with libxc, Hellmann–Feynman checks, and meta-GGAs in a field (bare τ vs the gauge-invariant current-corrected τ̃, gauge-origin test, SCF convergence near the τ̃ ≥ τ_W bound). | ~30 min |
| [LagrangianTDDFT1D](notebooks/LagrangianTDDFT1D.ipynb) | Time-dependent DFT in the Lagrangian (co-moving) frame of Tokatly, in 1D: real-time propagation, the harmonic potential theorem, reference vs current configuration, deformation-based xc memory. | ~5 min |
| [LagrangianTDDFT2D](notebooks/LagrangianTDDFT2D.ipynb) | The same in 2D for a Coulomb quantum dot: material points carrying the deformation gradient (as in the material point method), the exchange-only elastic TDLDA stress, and the scissors mode compared with the adiabatic LDA. | ~25 min |

## Running

Requires [Julia](https://julialang.org) (tested with 1.12) and Jupyter with the IJulia kernel.

```julia
using Pkg
Pkg.add(["IJulia", "Plots", "FastGaussQuadrature"])   # LinearAlgebra, SparseArrays, Printf, Random are standard libraries
```

Then open a notebook in Jupyter or VS Code and run all cells. The 2D notebooks are faster with threads,
e.g. start Jupyter with `JULIA_NUM_THREADS=4`. Memory use stays below about 3 GB.

**MagneticDot2D also needs [libxc](https://libxc.gitlab.io)** as a shared library (tested with libxc 7.0). It is
called directly through `ccall`. Point the notebook to it with

```bash
export LIBXC_LIB=/path/to/libxc.so
```

before starting Jupyter.

## Conventions

- Atomic units throughout (Hartree, bohr). 1D models use the soft-Coulomb interaction 1/√(x² + 1); the 2D dots use the
  full Coulomb 1/r.
- Finite elements: Lobatto (Gauss–Lobatto–Legendre nodal) basis of degree p, Gauss quadrature, Dirichlet or periodic
  boundaries.

## License

BSD 2-Clause, see [LICENSE](LICENSE).
