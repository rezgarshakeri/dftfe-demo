# dftfe-demo

Small, self-contained Julia notebooks on real-space finite-element density functional theory (DFT), in 1D and 2D.
Each one builds the method from scratch (finite elements, Kohn–Sham equations, self-consistency) and checks it
against exact results, so you can see every step that a production code like
[DFT-FE](https://github.com/dftfeDevelopers/dftfe) does in 3D.

All notebooks are saved **with outputs**, so you can read them on GitHub without running anything.

## Where to start

**Background assumed.** Undergraduate quantum mechanics (the Schrödinger equation, eigenstates, spin and the Pauli
principle), linear algebra (eigenvalue problems), and the basics of the finite-element method (weak form, shape functions,
quadrature); the [Primer1D](notebooks/Primer1D.ipynb) notebook introduces all of these as they are needed. For an in-depth
study of the finite-element basis used here, see
[FEM1D](https://github.com/rezgarshakeri/fe-demo/blob/main/notebooks/FEM1D.ipynb) in the companion fe-demo repository.

**Reading order for someone new to DFT.** Steps 0–3 are the core; the rest can be read in any order.

0. [Primer1D](notebooks/Primer1D.ipynb): finite elements from scratch, the variational principle, the two-electron problem,
   Hartree and Hartree–Fock, the ideas of DFT and the LDA, all on a 1D helium atom; ends with a glossary.
1. [AllElectron1D](notebooks/AllElectron1D.ipynb), Sections 1–5: the many-electron problem, why DFT works
   (Hohenberg–Kohn, Kohn–Sham), the finite-element discretization, the self-consistent field loop, and molecules.
   Stop before Section 6 on a first read.
2. [RadialAtom1D](notebooks/RadialAtom1D.ipynb), Sections 1–7: the same method for real 3D atoms, with the local
   density approximation derived and the results checked against reference data.
3. [RadialPseudo1D](notebooks/RadialPseudo1D.ipynb): gradient-corrected functionals (PBE) and pseudopotentials, which
   is how most DFT-FE calculations are run.
4. [ConfigurationalForces1D](notebooks/ConfigurationalForces1D.ipynb): forces on atoms, geometry optimization and
   molecular dynamics.
5. [AllElectron1D](notebooks/AllElectron1D.ipynb), Sections 7–8: crystals and k-points, and the eigensolver DFT-FE uses
   (Chebyshev filtering), with a map to DFT-FE's input parameters; then [RadialAtomCUDA](notebooks/RadialAtomCUDA.ipynb)
   for the GPU version.

**Advanced and research topics**, best read after the core: inverse DFT (AllElectron1D Section 9),
[MagneticDot2D](notebooks/MagneticDot2D.ipynb) (DFT in a magnetic field, meta-GGAs), and the time-dependent
[LagrangianTDDFT1D](notebooks/LagrangianTDDFT1D.ipynb) / [LagrangianTDDFT2D](notebooks/LagrangianTDDFT2D.ipynb).

## Notebooks

| notebook | topic | run time |
|---|---|---|
| [Primer1D](notebooks/Primer1D.ipynb) | **Start here.** A 1D helium atom solved five ways: finite elements built by hand (linear, then high order), the variational principle, the exact two-electron wavefunction, Hartree (and its self-interaction), Hartree–Fock (exchange), Kohn–Sham DFT with LDA exchange, and the correlation energy; functional derivatives, the SCF loop, and a glossary of DFT and finite-element terms. | ~30 s |
| [AllElectron1D](notebooks/AllElectron1D.ipynb) | All-electron DFT in 1D, from the exact many-body ground state to k-points: Kohn–Sham equations, finite elements, SCF and mixing, molecules (H₂, H₄, LiH), forces, Bloch states and k-point sampling, the overlap matrix, Chebyshev-filtered subspace iteration, a map to DFT-FE's input parameters, and inverse DFT (the exact Kohn–Sham potential from an exact density). | ~7 min |
| [RadialAtom1D](notebooks/RadialAtom1D.ipynb) | Real 3D atoms with 1D finite elements: spherical symmetry reduces Kohn–Sham to radial equations with the true −Z/r potential. The weak form with r² weights, graded meshes and the nuclear cusp, radial Poisson, LDA/LSD (Slater + VWN5) derived and coded, SCF, all-electron energies matching the NIST reference data (H–Ar, LSD H and N) to 10⁻⁶ Ha, mesh convergence, DFT-FE's smeared nuclear charges, and spherical jellium shell structure. Inspired by [ks1d](https://github.com/bikashkanungo/ks1d). | ~1.5 min |
| [RadialPseudo1D](notebooks/RadialPseudo1D.ipynb) | Norm-conserving (ONCV) pseudopotentials the DFT-FE way, on the radial atom: PBE in the FE weak form (derivatives by Enzyme.jl; all-electron PBE energies He–Kr to 10⁻⁹ Ha), reading DFT-FE's own UPF files with its converter's conventions, local and nonlocal parts (C·D·Cᵀ as in `AtomicCenteredNonLocalOperator`), pseudo-atom eigenvalues vs the ONCVPSP reference, norm conservation, nonlinear core correction, smeared-charge electrostatics for the local part, all-electron vs pseudopotential Kr, transferability. | ~1.5 min |
| [ConfigurationalForces1D](notebooks/ConfigurationalForces1D.ipynb) | How DFT-FE computes ionic forces: a 1D molecule model with local (screened-Poisson) electrostatics and smeared nuclei, Hellmann–Feynman forces and the egg-box effect on a fixed mesh, DFT-FE's Gaussian mesh-motion generator and the Pulay error, the configurational force (Eshelby tensor term by term, assembled on mesh vertices as in `configurationalForce.cc`) matching finite differences of the discrete energy to 10⁻⁹, generator choices, LBFGS geometry optimization, velocity-Verlet BOMD energy conservation, and stress from an affine generator. | ~2 min |
| [RadialAtomCUDA](notebooks/RadialAtomCUDA.ipynb) | The radial atom on an NVIDIA GPU with CUDA.jl, built the way DFT-FE uses GPUs: matrix-free cell-level H·X (gather → batched GEMM → atomic scatter), Chebyshev-filtered subspace iteration with CholGS and Rayleigh–Ritz, matrix-free CG Poisson, LDA by GPU broadcasting, krypton vs NIST, the width of all-electron spectra, mixed FP32/FP64 precision and its limits, and benchmarks. | ~2 min |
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

**RadialPseudo1D also needs `Pkg.add("Enzyme")`** and the UPF files that ship with DFT-FE: clone
[DFT-FE](https://github.com/dftfeDevelopers/dftfe) and point the notebook to it with `export DFTFE_DIR=/path/to/dftfe`
(default `~/DFT-FE/dftfe`).

**RadialAtomCUDA needs an NVIDIA GPU** and `Pkg.add("CUDA")` (tested with CUDA.jl 6, driver 580). CUDA.jl brings its own
CUDA libraries. If your `LD_LIBRARY_PATH` contains a system CUDA toolkit (e.g. for building DFT-FE), the two get mixed and
cuBLAS fails with `undefined symbol: cublasLt…`. Start Jupyter without it:

```bash
env -u LD_LIBRARY_PATH jupyter lab
```

## Conventions

- Atomic units throughout (Hartree, bohr). AllElectron1D and LagrangianTDDFT1D use the soft-Coulomb interaction
  1/√(x² + 1); ConfigurationalForces1D uses the exponential interaction A·e^(−κ|x|), whose electrostatics is a local
  PDE; the 2D dots use the full Coulomb 1/r; the radial notebooks use the true 3D Coulomb −Z/r.
- Finite elements: Lobatto (Gauss–Lobatto–Legendre nodal) basis of degree p, Gauss quadrature, Dirichlet or periodic
  boundaries.

## License

BSD 2-Clause, see [LICENSE](LICENSE).
