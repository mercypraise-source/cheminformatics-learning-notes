# Cheminformatics & Computational Drug Discovery Notes

Learning log, runnable notebooks, and concise study notes documenting my transition from wet-lab/analytical chemistry into Python, cheminformatics, and machine learning for medicinal chemistry and toxicology.

> **Note:** These documents represent personal study notes, code summaries, and learning exercises from scientific computing and cheminformatics tutorials rather than primary research data or validated drug-discovery pipelines.

## Tools & Environment
* **Language:** Python
* **Environment:** Google Colab & Jupyter Notebooks
* **Libraries:** Pandas, NumPy, RDKit, scikit-learn

## Repository Structure
* `01-python-pandas-basics/` — Python syntax, data handling with Pandas, and chemical dataset manipulation (MolSSI)
* `02-rdkit-molecular-featurization/` — SMILES strings, physicochemical descriptors (MW, LogP, TPSA), Morgan fingerprints, and Tanimoto similarity
* `03-bioactivity-and-cadd/` — Fetching bioactivity data (ChEMBL), drug-likeness filtering, and ligand-based workflows (TeachOpenCADD)
* `04-ml-models-benchmarks/` — Baseline predictive models (Random Forest) on solubility, toxicology (Tox21), and kinase binding datasets

## Learning Roadmap & Progress Log
- [ ] **Phase 1:** Scientific Python & Pandas fundamentals (*MolSSI: Python for Data Science in Chemistry*)
- [ ] **Phase 2:** Molecular representation & descriptors with RDKit
- [ ] **Phase 3:** Computer-aided drug design workflows (*TeachOpenCADD*)
- [ ] **Phase 4:** First predictive QSAR/toxicity model with scikit-learn

## Primary Learning Resources
* [MolSSI: Python for Data Science in Chemistry](https://education.molssi.org/python-data-science-chemistry/intro.html)
* [TeachOpenCADD (Volkamer Lab)](https://github.com/volkamerlab/teachopencadd)
* [DeepChem Tutorials](https://github.com/deepchem/deepchem)

## Contents

* [`01-python-pandas-basics/notes.md`](01-python-pandas-basics/notes.md) — Working with Pandas DataFrames (MolSSI Session 1): loading CSVs, `.head()`/`.info()`/`.describe()`/`.shape`, `.iloc`/`.loc` indexing, boolean masks & `.query()`, sorting, broadcasting, `.applymap()`/`.apply()`, and `axis` / Series vs. DataFrame.
* [`02-numpy-arrays/notes.md`](02-numpy-arrays/notes.md) — Working with NumPy Arrays (MolSSI Session 2): DataFrames vs. arrays, `.to_numpy()`, `dtype` behavior, `.reshape()` with `-1`, slicing multi-dimensional arrays, and reshaping 1D Series.
