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
  
* **Dataset:** Delaney aqueous solubility dataset (ESOL predicted and measured log solubility in mol/L plus molecular descriptors) stored in CSV (comma-separated values) format.
* Load a CSV file into a DataFrame (`df`):
  ```python
  df = pd.read_csv("data/delaney-processed.csv")

df.iloc[35]       # Gets row at index 35
df.iloc[35, :3]   # Gets row 35 and the first 3 columns (columns 0, 1, 2)

df.index
df.columns

df.rename(columns={"old_name": "new_name"}, inplace=True)

df.loc[35]
df.loc[35, "smiles"]

df["Compound ID"]
df[["Compound ID", "smiles"]]

df[df["Polar Surface Area"] > 17]

df.query("`Polar Surface Area` > 17")



