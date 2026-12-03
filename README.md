# Exact Diagonalization of the Toric Code

**Topological Order, Anyons, and Emergent $\mathbb{Z}_2$ Gauge Structure**

A computational investigation of intrinsic topological order, fractionalized excitations, quantum entanglement, stabilizer quantum codes, equilibrium thermodynamics and coherent quantum dynamics.

## Overview

This project reconstructs the toric code directly from its microscopic spin Hamiltonian, using Python and exact diagonalization (ED). It connects the local stabilizer algebra to globally encoded quantum information, then examines how that information responds to perturbations, thermal occupation and unitary quenches.

The main calculations use a periodic $2\times2$ square lattice with eight edge qubits and a 256-dimensional Hilbert space. Sparse operators are used for Hamiltonian and string construction; the complete spectrum is obtained by dense Hermitian diagonalization. Analytical identities and asymptotic predictions are compared with numerical results throughout the notebook.

## Model

The unperturbed Hamiltonian is

$$
H_0=-J_e\sum_s A_s-J_m\sum_p B_p,\qquad
A_s=\prod_{\ell\in s}\sigma_\ell^x,\qquad
B_p=\prod_{\ell\in\partial p}\sigma_\ell^z.
$$

Qubits reside on edges, with periodic boundary conditions in both directions. Unless otherwise specified, $J_e=J_m=1$ and $\hbar=k_B=1$. The computational basis uses site 0 as the most significant bit.

The global stabilizer constraints $\prod_s A_s=\prod_p B_p=I$ leave six independent stabilizers, giving a four-dimensional ground space and two encoded logical qubits.

Local field perturbations are introduced through

$$
H(h_x,h_z)=H_0-h_x\sum_\ell X_\ell-h_z\sum_\ell Z_\ell.
$$

## Key results

| Quantity | Analytical prediction | Numerical result |
|---|---:|---:|
| Ground-state energy | −8 | −8 |
| Ground-state degeneracy | 4 | 4 |
| Excitation gap | 4 | 4 |
| Mutual $e$–$m$ braiding phase | $\pi$ | $\pi$ |
| Code distance | 2 | 2 |
| Weak pure-$Z$ field splitting exponent | 2 | 2.005423 |
| Weak-field splitting coefficient | 4 | 4.00059994 |
| Thermal activation energy | 4 | 3.987864 |
| Short-time leakage exponent | 2 | 1.984851 |
| Short-time leakage coefficient | 0.54 | 0.53999912 |

The coefficient ratios are evaluated at $h_z=0.01$ and $t=0.001$, respectively; the dynamical coefficient refers to the weak symmetric quench $h_x=h_z=0.15$ and the selected initial topological state. The fitted exponents use finite parameter windows. These comparisons are numerical consistency checks, not independent experimental measurements or statistical uncertainty estimates.

### Exact spectrum

| Energy | Degeneracy |
|---:|---:|
| −8 | 4 |
| −4 | 48 |
| 0 | 152 |
| 4 | 48 |
| 8 | 4 |

### Three quantitative benchmarks

- **Perturbative protection:** $\delta_{\mathrm{top}}=E_3-E_0\simeq4h_z^2$ in the weak pure-$Z$ field limit. The first-order projection of the perturbation vanishes.
- **Thermal activation:** $1-P_{\mathrm{GS}}(T)\simeq12e^{-4/T}$ at low temperature. The fitted activation energy recovers the exact excitation gap.
- **Coherent dynamics:** $1-P_{\mathrm{code}}(t)\simeq0.54t^2$ at short times for the specified weak quench. The coefficient agrees with $\langle\psi_0|VQV|\psi_0\rangle$, where $Q=I-P_{\mathrm{GS}}$.

### Physical conclusions

- Open electric and magnetic strings create pairs of $e$ and $m$ anyons. Extending the tested strings does not increase their excitation energy at the solvable point.
- Non-contractible loops act as logical Pauli operators. Their crossing algebra reproduces the mutual semionic phase of electric and magnetic anyons.
- Single-edge reduced density matrices are identical across the ground-state sectors. A subsystem supporting a logical loop can distinguish opposite loop eigenvalues even when its entanglement entropy is unchanged.
- The minimal toric code is an $[[8,2,2]]$ stabilizer code. All 24 single-qubit Pauli errors are detectable, but arbitrary unknown single-qubit errors are not all correctable. An incorrect recovery may eliminate the syndrome while implementing a logical error.
- The canonical thermal entropy approaches $\ln4$ as $T\to0^+$ and $\ln256$ as $T\to\infty$.
- Under a pure $Z$ quench the electric logical loop eigenvalues and magnetic fluxes are exactly conserved. A generic $XZ$ quench allows coherent logical-sector redistribution and code-space leakage. Return probability and code-space occupation are distinct diagnostics.

## Notebook structure

| Chapter | Topic |
|---:|---|
| 1 | From Conventional Order to Topological Order |
| 2 | The Toric Code Hamiltonian and Periodic Lattice Geometry |
| 3 | Stabilizer Operators and Sparse Hamiltonian Construction |
| 4 | Topological Sectors and Non-Contractible Loop Operators |
| 5 | Anyonic Excitations and Open String Operators |
| 6 | Anyon Braiding and Mutual Statistics |
| 7 | Emergent $\mathbb{Z}_2$ Gauge Structure and Wilson Loops |
| 8 | Perturbations and Stability of Topological Order |
| 9 | Entanglement Structure and Topological Signatures |
| 10 | Quantum Error Correction and Stabilizer Syndromes |
| 11 | Finite-Temperature Physics and Thermal Fragility |
| 12 | Real-Time Dynamics and Topological Memory |
| 13 | Conclusions, Limitations and Outlook |

## Numerical methods

- Binary computational-basis indexing and sparse Pauli-string construction.
- Stabilizer commutation, involution and global-constraint tests.
- Full Hermitian exact diagonalization using NumPy.
- Projection onto the ground-state manifold and simultaneous resolution of logical sectors.
- Reduced density matrices, entanglement spectra and trace distances.
- Degenerate perturbation theory, log–log fits and canonical Boltzmann weights.
- Sparse matrix exponential action with `scipy.sparse.linalg.expm_multiply`.

## Getting started

The notebook records Python 3.12.5 in its metadata. Its main third-party dependencies are NumPy, SciPy and Matplotlib, together with a Jupyter-compatible environment.

Create an environment (recommended) and install the dependencies:

```bash
python -m venv .venv
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

Or on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Then install the packages and launch JupyterLab:

```bash
python -m pip install numpy scipy matplotlib jupyterlab
python -m jupyterlab
```

Open the `.ipynb` notebook, select the environment's Python kernel, and run all cells from the beginning. The notebook can also be opened in VS Code with the Python and Jupyter extensions.

The final reviewed notebook contains 13 chapters and saved execution outputs. For reproducibility in a new environment, use **Restart Kernel and Run All**. Exact library versions are not pinned in the supplied notebook; small floating-point differences may occur.

## Suggested repository structure

For a clean repository, rename the versioned notebook to `toric_code.ipynb` if desired:

```text
toric-code/
├── README.md
├── toric_code.ipynb
├── REFERENCES.md
└── references.bib
```

## Scope and limitations

The minimal torus is sufficient to reproduce the exact stabilizer and logical-operator algebra, but not to perform controlled thermodynamic-limit scaling.

- The field-induced spectral rearrangements and thermal heat-capacity peak are finite-size crossovers, not determinations of critical points.
- The braiding calculation implements the net string-operator algebra rather than continuous adiabatic motion.
- On the $2\times2$ torus, even a plaquette-edge subsystem can contain non-contractible dual-loop support. Equal reduced density matrices for the chosen logical basis on that subsystem do not establish indistinguishability for arbitrary encoded superpositions.
- The theoretical topological entanglement entropy is $\gamma=\ln2$; a controlled numerical Kitaev–Preskill or Levin–Wen extraction is not performed.
- Occupation outside the unperturbed code space need not imply destruction of the dressed topological phase.
- Equilibrium thermal probabilities do not determine relaxation rates or memory lifetimes. Unitary quench recurrences are not autonomous error correction or irreversible decoherence.

Future extensions include larger lattices, matrix-free and stabilizer methods, finite-size scaling, explicit decoding, thermal-bath dynamics and other lattice gauge or topological models.

## References

See [REFERENCES.md](REFERENCES.md) for an annotated reading list and [references.bib](references.bib) for machine-readable citations. The bibliography identifies named theoretical constructions in the notebook and separately documents additional supporting literature.

The project is a computational and educational reconstruction of established theoretical physics, with numerical tests performed on a finite lattice.
