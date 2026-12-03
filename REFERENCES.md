# References and Further Reading

This bibliography accompanies *Exact Diagonalization of the Toric Code*. The final notebook names the Kitaev–Preskill, Levin–Wen and Knill–Laflamme constructions but does not contain a formal citation list. The original model paper and algorithm paper are included as identifiable foundational and methodological sources; additional papers are curated supporting literature, not a claim that every paper was consulted during notebook development. DOI links point to publication records; arXiv links are included where identified.

## Foundational model

**A. Yu. Kitaev (2003).** [Fault-tolerant quantum computation by anyons](https://doi.org/10.1016/S0003-4916(02)00018-0). *Annals of Physics* **303**, 2–30.

Chapters 1–7, 10. Foundational paper introducing the model, string operators, anyons and topological quantum computation. [arXiv](https://arxiv.org/abs/quant-ph/9707021).

BibTeX key: `kitaev2003`.

## Constructions explicitly named in the notebook

**A. Kitaev and J. Preskill (2006).** [Topological entanglement entropy](https://doi.org/10.1103/PhysRevLett.96.110404). *Physical Review Letters* **96**, 110404.

Chapters 9, 13. Original construction of the universal topological entropy contribution. The notebook discusses this construction, without a controlled numerical extraction. [arXiv](https://arxiv.org/abs/hep-th/0510092).

BibTeX key: `kitaevPreskill2006`.

**M. Levin and X.-G. Wen (2006).** [Detecting topological order in a ground state wave function](https://doi.org/10.1103/PhysRevLett.96.110405). *Physical Review Letters* **96**, 110405.

Chapters 9, 13. Alternative topological entropy construction discussed in the notebook. [arXiv](https://arxiv.org/abs/cond-mat/0510613).

BibTeX key: `levinWen2006`.

**E. Knill and R. Laflamme (1997).** [Theory of quantum error-correcting codes](https://doi.org/10.1103/PhysRevA.55.900). *Physical Review A* **55**, 900–911.

Chapter 10. Original error-correction criterion used to demonstrate the ambiguity of single-qubit recovery. [arXiv](https://arxiv.org/abs/quant-ph/9604034).

BibTeX key: `knillLaflamme1997`.

## Numerical method used in the notebook

**A. H. Al-Mohy and N. J. Higham (2011).** [Computing the action of the matrix exponential, with an application to exponential integrators](https://doi.org/10.1137/100788860). *SIAM Journal on Scientific Computing* **33**, 488–511.

Chapter 12. Numerical algorithm underlying the matrix-exponential action used for unitary propagation.

BibTeX key: `almohyHigham2011`.

## Additional supporting literature

**E. Dennis, A. Kitaev, A. Landahl and J. Preskill (2002).** [Topological quantum memory](https://doi.org/10.1063/1.1499754). *Journal of Mathematical Physics* **43**, 4452–4505.

Chapters 4, 10–11. Background for homological logical operators, decoding and topological quantum memory. [arXiv](https://arxiv.org/abs/quant-ph/0110143).

BibTeX key: `dennis2002`.

**J. B. Kogut (1979).** [An introduction to lattice gauge theory and spin systems](https://doi.org/10.1103/RevModPhys.51.659). *Reviews of Modern Physics* **51**, 659–713.

Chapter 7. Background on lattice gauge theory, Wilson loops and confinement.

BibTeX key: `kogut1979`.

**S. Bravyi, M. B. Hastings and S. Michalakis (2010).** [Topological quantum order: Stability under local perturbations](https://doi.org/10.1063/1.3490195). *Journal of Mathematical Physics* **51**, 093512.

Chapters 8, 13. Rigorous stability framework beyond the finite-size perturbation tests in the notebook. [arXiv](https://arxiv.org/abs/1001.0344).

BibTeX key: `bravyiHastingsMichalakis2010`.

**A. Hamma, R. Ionicioiu and P. Zanardi (2005).** [Bipartite entanglement and entropic boundary law in lattice spin systems](https://doi.org/10.1103/PhysRevA.71.022315). *Physical Review A* **71**, 022315.

Chapter 9. Stabilizer-state entanglement and boundary-law context for the reduced density matrix calculations.

BibTeX key: `hamma2005`.

**C. Castelnovo and C. Chamon (2007).** [Entanglement and topological entropy of the toric code at finite temperature](https://doi.org/10.1103/PhysRevB.76.184442). *Physical Review B* **76**, 184442.

Chapter 11. Further reading on finite-temperature entanglement, with a specific energy-scale separation; not a calculation reproduced here.

BibTeX key: `castelnovoChamon2007`.

**R. Alicki, M. Fannes and M. Horodecki (2009).** [On thermalization in Kitaev's 2D model](https://doi.org/10.1088/1751-8113/42/6/065303). *Journal of Physics A: Mathematical and Theoretical* **42**, 065303.

Chapters 11–13. Thermalization in a weak-coupling Markovian model, relevant to the distinction between equilibrium, coherent dynamics and thermal memory. [arXiv](https://arxiv.org/abs/0810.4584).

BibTeX key: `alicki2009`.

## Software

- [NumPy](https://numpy.org/) — array operations and Hermitian diagonalization.
- [SciPy](https://scipy.org/) — sparse operators and matrix-exponential action.
- [Matplotlib](https://matplotlib.org/) — scientific figures.
- [Project Jupyter](https://jupyter.org/) — executable notebook environment.

The notebook metadata records Python 3.12.5; package versions are not explicitly recorded.
