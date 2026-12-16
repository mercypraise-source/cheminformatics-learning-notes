# Introduction to Scientific Python Libraries — Session 2: Working with NumPy Arrays

## Session Overview

### Guiding Questions
* When should I use NumPy arrays instead of Pandas DataFrames?
* What does the shape of a NumPy array mean?
* How can I reshape arrays?

### Learning Objectives
* Convert data from a Pandas DataFrame to a NumPy array.
* Use the `.reshape()` function to reshape a NumPy array.

---

## Core Concepts: Pandas DataFrames vs. NumPy Arrays

* **Foundation:** Pandas DataFrames are built on top of a data structure known as the **NumPy array**.
* **When to use Pandas DataFrames:**
  * Your data is **2-dimensional** (rows and columns).
  * Your data is **labeled** (named rows/columns).
  * Your data has **mixed types** (strings, integers, floats together).
  * You want to easily compute summary **statistics**.
* **When to use NumPy Arrays:**
  * You have **higher-dimensional data** (a collection of 2-dimensional arrays, i.e., n-dimensional).
  * You need to perform **advanced mathematics** such as linear algebra.
  * You are using a library that requires NumPy arrays (such as **scikit-learn**).

---

## Step 1: Importing Libraries, Loading Data & Renaming Columns

* First load the dataset into a Pandas DataFrame before converting it into a NumPy array.
* Rename the long solubility column headers again for more convenient referencing.

```python
import pandas as pd
import numpy as np

df = pd.read_csv("data/delaney-processed.csv")
df.head()

df.rename(
    columns={
        "ESOL predicted log solubility in mols per litre": "ESOL solubility (mol/L)",
        "measured log solubility in mols per litre": "measured solubility (mol/L)",
    },
    inplace=True,
)
```

---

## Step 2: Converting a Pandas DataFrame to a NumPy Array

* Use the `.to_numpy()` method to convert a DataFrame into a NumPy array.
* Both the Pandas DataFrame and the resulting NumPy array keep the exact same `.shape` (`(1128, 10)`).
* **Understanding `dtype=object` on Mixed Data:**
  * At the end of `print(np_array)` (or via `np_array.dtype`), you will see `dtype=object` (`dtype('O')`).
  * When converting the full DataFrame, Pandas assigns the simplest single data type that can hold everything. Because the DataFrame has a mix of strings (`Compound ID`, `smiles`) and numbers, the assigned NumPy array type is `object`, even though individual elements retain their underlying Python types (`str` vs. `float`).

```python
np_array = df.to_numpy()
print(np_array)

df.shape        # (1128, 10)
np_array.shape  # (1128, 10)

np_array.dtype  # dtype('O')

print(np_array[0, 0])        # Amygdalin
print(type(np_array[0, 0]))  # <class 'str'>

print(np_array[0, 1])        # -0.774
print(type(np_array[0, 1]))  # <class 'float'>
```

---

## Step 3: Reshaping NumPy Arrays (`.reshape()`)

* **Why Reshape?**
  * NumPy arrays are **n-dimensional** (they can have more than two dimensions) and, unlike Pandas DataFrames, **can be reshaped**.
  * When fitting models with **scikit-learn** later in the workshop, arrays must have the exact shape the algorithm expects.
* **Creating a Pure Numeric Array First:**
  * Selecting just the two numeric solubility columns gives shape `(1128, 2)` and `dtype('float64')`.
* **Using `.reshape()` and `-1` (Unknown Dimension):**
  * Inside `.reshape()`, list the target size for each dimension.
  * For example, `numbers` can be reshaped from 2D `(1128, 2)` into a 3D array with shape `(1128, 1, 2)`—rows with one column, stacked across a third dimension.
  * Passing `-1` for a dimension tells NumPy to automatically calculate whatever size fits the remaining specified dimensions.

```python
numbers = df[["ESOL solubility (mol/L)", "measured solubility (mol/L)"]].to_numpy()
numbers.shape  # (1128, 2)
numbers.dtype  # dtype('float64')

# Reshape so each "category" is its own 2D array:
numbers_reshaped = numbers.reshape(-1, 1, 2)
print(numbers_reshaped.shape)  # (1128, 1, 2)
```

---

## Step 4: Slicing Reshaped Arrays & Reshaping 1D Series

* **Slicing Multi-Dimensional Arrays:**
  * Use comma-separated indices (`:`) for each dimension to extract specific subsets from 2D vs. 3D arrays.
* **Reshaping 1D Pandas Series:**
  * By default, a single Pandas column (Series) is **1-dimensional**, so converting it with `.to_numpy()` yields a 1D array that often needs `.reshape(-1, 1)` to become a 2D column vector.

```python
# Get ESOL values from the 3D reshaped array:
numbers_reshaped[:, :, 0]
# Output:
# array([[-0.974],
#        [-2.885],
#        [-2.579],
#        ...,
#        [-3.323],
#        [-2.245],
#        [-4.32 ]])

# Compare with slicing the 2D array:
numbers[:, 0]
# Output:
# array([-0.974, -2.885, -2.579, ..., -3.323, -2.245, -4.32])

# Get measured solubility values from the 3D reshaped array:
numbers_reshaped[:, :, 1]
# Output:
# array([[-0.77 ],
#        [-3.3  ],
#        [-2.06 ],
#        ...,
#        [-3.091],
#        [-3.18 ],
#        [-4.522]])

# Reshaping a 1D Pandas Series into a 2D array:
names = df["Compound ID"].to_numpy()
print(names)

names = names.reshape(-1, 1)
print(names)
```

---

## Key Points
* Pandas DataFrames are built on top of NumPy arrays.
* NumPy arrays hold elements of a single uniform data type (`dtype`).
* NumPy is designed for fast numerical and multi-dimensional scientific computing.
