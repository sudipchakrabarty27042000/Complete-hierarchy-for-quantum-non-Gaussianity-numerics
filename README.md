# Complete Hierarchy for Quantum Non-Gaussianity: numerics

This repository contains the Jupyter notebook that reproduces every number, table and figure of the Letter
**"Complete Hierarchy for Quantum Non-Gaussianity"** by Sudip Chakrabarty, its End Matter and its Supplemental Material (SM).

The Letter proves that a state of light is a mixture of Gaussian states if and only if, for every number of copies,
it extends to a state of the copies that is left unchanged by all linear-optical networks fixing their sum mode.
Each level of the resulting hierarchy is a semidefinite program that certifies lower bounds on the robustness
of genuine non-Gaussianity. The notebook implements these programs, verifies their certificates, and applies them
to the lossy single photon, Fock states and a lossy Yurke-Stoler cat.

## Repository structure

```
numerics.ipynb     the notebook, stored with all outputs and figures inline
figs/              the figures of the Letter (fig1, fig2) and of the SM (figS1 to figS7), as PDF
data/              the numbers plotted in Fig. 2 of the Letter, as CSV files
requirements.txt   Python packages needed to run the notebook
LICENSE            MIT License
```

The notebook is self-contained. All code is defined in its cells, and it reads no external files.
Every result and every figure can be read on GitHub without running it.

## Contents of the notebook

0. Setup.
1. Largest one-photon probabilities in each photon-number sector (Sec. S4 of the SM, Fig. S1).
2. States with at most one photon (Theorem 4, Fig. 2(a), Fig. S3).
3. Exact robustness of genuine non-Gaussianity for diagonal states and Fock states (Secs. S7 and S8).
4. Certified bounds for the lossy single photon (Fig. 2(c), Figs. S1 and S2) and their verification (Sec. S4.6).
5. Lossy Fock thresholds, rate of convergence (Proposition 1, Fig. S4), postselected measurements (Fig. S5),
   measurable witnesses (Fig. S6), several modes per copy (Sec. S12) and states produced in experiments (Fig. S7).
6. The lossy Yurke-Stoler cat (Fig. 2(b), Sec. S5, Tables S2 and S3): certified bounds at levels 3 and 4,
   the direct optimization over Gaussian states, the multicopy tests of Dai, Paris and Zhang,
   the optimized Wigner-function criterion of Genoni et al., and the homodyne sample counts.
7. Numerical checks of the proof for the two-photon state (Proposition S10).
8. The data of Fig. 2, printed and saved in `data/`, and all figures, displayed inline and saved in `figs/`.

## Data files

| File | Content |
|------|---------|
| `fig2a_region_k{3,4,5,6,8}.csv` | Boundary of the set of states with at most one photon that have invariant extensions to *k* copies (coherence, one-photon probability) |
| `fig2b_cat.csv` | Lossy Yurke-Stoler cat with α = 1.5: certified bounds at levels 3 and 4, upper estimates, direct optimization over Gaussian states, Wigner minimum |
| `fig2c_lossy_photon.csv` | Lossy single photon: exact robustness and certified bounds at levels 3, 4 and 5 |

## Requirements

Python 3.10 or later:

```
pip install -r requirements.txt
```

## Running

```
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 numerics.ipynb
```

A full run from scratch takes several hours on one core and needs about 6 GB of memory.
Expensive intermediate results are stored in the folder `cache/` as soon as they are computed,
so an interrupted run resumes where it stopped. Delete `cache/` to recompute everything.

## Citation

If you use this code, please cite

```
@article{Chakrabarty2026QNG,
  author = {Chakrabarty, Sudip},
  title  = {Complete Hierarchy for Quantum Non-Gaussianity},
  year   = {2026}
}
```

## License

MIT License, see `LICENSE`.
