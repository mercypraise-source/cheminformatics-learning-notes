# Introduction to Scientific Python Libraries — Session 1: Working with Pandas DataFrames

## Session Overview & Core Libraries
* **Pandas:** Library for working with 2D tabular data (rows and columns), widely used in data science and analysis.
* **NumPy (Numerical Python):** Used for working with numerical and higher-dimensional data via n-dimensional arrays (`ndarray`), enabling fast computations across the scientific Python ecosystem.
* **Matplotlib:** Well-established plotting and data visualization library for Python.

### Session Learning Objectives
* Load a CSV file into a Pandas DataFrame.
* Access rows, columns, and subsets of data using integer positions (`.iloc`) and labels (`.loc`).
* Filter and sort chemical datasets.
* Perform vectorized calculations (broadcasting) and apply functions (`.applymap()`, `.apply()`) across columns and rows.
* Understand axes (`axis=0` vs. `axis=1`) and the difference between a **DataFrame** (2D) and a **Series** (1D).

---

## 1. Importing & Loading Data
* Import Pandas using its standard alias:
  ```python
  import pandas as pd
