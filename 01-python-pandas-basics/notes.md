# Introduction to Scientific Python Libraries — Session 1: Working with Pandas DataFrames

## Session Overview & Core Libraries
* In this session, we learn how to use **Pandas**, **NumPy**, and **Matplotlib**.
* **Pandas:** A Python library for working with 2D tabular data (rows and columns) for data analysis and manipulation; widely used in data science.
* **NumPy (Numerical Python):** Used for working with numerical and higher-dimensional data. Its core data structure, the n-dimensional array (`ndarray`), enables much faster calculations than standard Python and forms the base of the scientific Python ecosystem.
* **Matplotlib:** A well-established plotting and data visualization library for Python.

### What We Will Learn in This Session
1. **Working with Pandas DataFrames:** How can I use Pandas to examine data?
2. **Working with NumPy Arrays:** When should I use NumPy arrays instead of Pandas DataFrames? What does the shape of a NumPy array mean? How can I reshape arrays?
3. **Creating Plots Using Matplotlib:** How can I create plots using Matplotlib?

---

## Working with Pandas DataFrames

### Guiding Question
* How can I use Pandas to examine data?

### Learning Objectives
* Load a CSV file into a Pandas DataFrame.
* Learn the different ways to access information in a DataFrame.
* Learn how to perform calculations on a column of data.
* Learn about built-in plotting in a DataFrame.

### Core Concepts & Data Structures
* Pandas is a Python library used for data analysis and manipulation.
* We work with two main data structures: **Pandas DataFrames** and **NumPy arrays**.
  * **Pandas DataFrames:** Specifically for 2-dimensional data organized into rows and columns.
  * **NumPy arrays:** Similar in some ways, but suited for working with higher-dimensional numerical data.
* In this session, we focus on accessing information in Pandas DataFrames and doing basic data manipulation and analysis.

---

## Workflow: From Raw Data to Analysis

1. **Import Pandas** (`import pandas as pd`).
2. **Load the dataset** into a DataFrame (`df = pd.read_csv(...)`).
3. **Inspect structure & types** using `.head()`, `.info()`, `.describe()`, and `.shape`.
4. **Select, filter, and sort data** using `.iloc`, `.loc`, column names, boolean masks, `.query()`, and `.sort_values()`.
5. **Transform & compute** across columns/rows using broadcasting, new columns, `.applymap()`, `.apply()`, and `axis` arguments.

---

## Step 1: Importing & Loading Data

* The first step when using Pandas is importing it, typically shortened to the alias `pd`.
* **Solubility Dataset:** The first dataset in this workshop contains molecular descriptors alongside aqueous solubility calculated using the **ESOL** method. It is downloaded from **MoleculeNet**, placed in the `data` folder, and stored as a **CSV** (comma-separated values) file—a format where commas separate values and which can also be opened in Excel.
* Later in the course, we will fit a model ourselves, while here we start by examining the data with Pandas.

```python
import pandas as pd

df = pd.read_csv("data/delaney-processed.csv")
```

---

## Step 2: Examining the Data

* Once `pd.read_csv()` runs, the loaded table is stored in a variable named `df`, which is a **Pandas DataFrame** with built-in methods for inspection:
  * **Previewing rows (`.head()`):** Displays the first 5 rows (e.g., showing columns like `Compound ID`, `Minimum Degree`, `Molecular Weight`, etc.).
  * **Checking columns & data types (`.info()`):** Shows column names, non-null counts, and data types (`dtypes`). Pandas automatically assigns data types based on column contents, and this DataFrame has **1,128** values in each column:
    * `dtypes: float64(4), int64(4), object(2)`
    * **`int64`:** Integer (whole) numbers, such as `Minimum Degree` or `Number of Rings`. (`64` refers to 64-bit computer memory and is not critical for day-to-day work here.)
    * **`float64`:** Floating-point (decimal) numbers, such as `Molecular Weight` and `log solubility`.
    * **`object`:** Non-numeric data or text (strings or mixed entries), such as `Compound ID` and `smiles` strings.
    * **Why data types matter for ML:** Machine learning models only read numbers, so `object` columns must be converted into numerical descriptors or molecular fingerprints first.
  * **Summary statistics (`.describe()`):** Computes statistics across columns with molecules, returning results only for numeric columns (`int64` and `float64`) rather than `object` columns.
  * **Dimensions (`.shape`):** Returns `(num_rows, num_columns)`—here `(1128, 10)`.

```python
df.head()
df.info()
df.describe()
df.shape
```

---

## Step 3: Accessing Data

* Pandas allows access to information in a DataFrame using both **data indexes** and **names**.
* Each DataFrame has an index (rows) and columns. Column names appear in bold at the top in `.head()`, and row names are listed in bold on the left.

### A. Accessing with Row and Column Numbers (`.iloc`)
* Access a particular row and column using `.iloc` followed by square brackets and row/column numbers.
* If you only put one number, it is assumed to be the row number.
* You can also specify columns by adding a second number or slice to the indexing.

```python
df.iloc[35]      # Gets row number 35
df.iloc[35, :3]  # Gets row 35 and columns up to position 3 (columns 0, 1, 2)
```

### B. Inspecting & Renaming Index and Column Names
* View index and column names using `df.index` and `df.columns`.
* Some column names are very long, so you can rename them to make accessing data more convenient.

```python
df.index
df.columns
df.rename(columns={"old_name": "new_name"}, inplace=True)
```

### C. Accessing with Names (`.loc` and Column Brackets)
* Because our index names are just numbers, `.loc` doesn't look that different from `.iloc` when accessing rows, and we can now also use column names.
* Pull a single column or several columns using column names.

```python
df.loc[35]
df.loc[35, "smiles"]
df["Compound ID"]
df[["Compound ID", "smiles"]]
```

---

## Step 4: Filtering & Sorting Data

### A. Filtering Data
* There are two ways filtering in DataFrames is typically done:
  1. **Boolean Mask:** First establish where something is true within a DataFrame, then use that `True`/`False` list to filter the DataFrame.
  2. **`.query()` Function:** Write your query as a string. If your column has a space, surround it with backticks (`` ` ``).

```python
df["Polar Surface Area"] > 17
df[df["Polar Surface Area"] > 17]
df.query("`Polar Surface Area` > 17")
```

### B. Sorting Data (`.sort_values()`)
* Pandas allows you to sort data using the `sort_values` method, listing the column(s) to sort by inside the function call.
* By default, values are sorted from lowest to highest, and the method returns a sorted DataFrame.
* If you include more than one column name, the DataFrame is sorted by the first column indicated, and then that sort is sorted by the second.
* **Caution:** In a sorted DataFrame, `.loc` and `.iloc` do **not** return the same values with the same number (`df_sorted.loc[934]` vs. `df_sorted.iloc[934]`).

```python
df_sorted = df.sort_values(["Number of H-Bond Donors", "Molecular Weight"])
df_sorted.head()
df_sorted.loc[934]
df_sorted.iloc[934]
```

---

## Step 5: Performing Operations on Multiple Cells & Functions

### A. Broadcasting
* Pandas DataFrames have **broadcasting**: if you are adding, subtracting, multiplying, or dividing a number on a column or DataFrame, it can be done all at once instead of with a `for` loop.
* Example: Expressing Polar Surface Area in $\text{nm}^2$ instead of $\text{\AA}^2$ by dividing each value by `100`, and saving it as a new column.
* You can also add, subtract, or multiply two columns with one another—for example, calculating the difference between predicted and measured solubility.

```python
df["Polar Surface Area"] / 100
df["Polar Surface Area (nm^2)"] = df["Polar Surface Area"] / 100
df["ESOL solubility (mol/L)"] - df["measured solubility (mol/L)"]
```

### B. Understanding Exercise
1. Rewrite `df.query("`Number of H-Bond Donors` > 3")` using the mask syntax for filtering data.
2. Save the difference between predicted and measured solubility in a column named `difference`.

```python
df[df["Number of H-Bond Donors"] > 3]
df["difference"] = df["ESOL solubility (mol/L)"] - df["measured solubility (mol/L)"]
```

### C. The `.applymap()` Method
* Sometimes the operations you want to do on a DataFrame can't be achieved with broadcasting.
* To perform an operation on every cell of a DataFrame subset, use `.applymap()`—for example, `len` (which works on strings) or a custom function such as counting `"C"`s in a SMILES string.

```python
df[["smiles", "Compound ID"]].applymap(len)

def count_carbons(smiles):
    return smiles.count("C")

df[["smiles", "Compound ID"]].applymap(count_carbons)
```

### D. The `.apply()` Method (for Rows, Columns, and Single Columns)
* The `.apply()` method applies a function to either rows or columns of a DataFrame.
* If you use it on a single column, the function is applied to every value.

```python
df["Compound ID"].apply(len)
df[["smiles", "Compound ID"]].apply(len)
```

---

## Step 6: Axes, Shapes, and DataFrame vs. Series

* **Axes and Shapes:**
  * Most functions in Pandas can be used on either the rows or the columns using the keyword `axis`.
  * By default, `axis` is set to `0` (rows), which runs **down** the rows (`axis=1` runs **across** the columns). Compare with `.iloc`, where element `0` is row (`axis 0`) and element `1` is column (`axis 1`).
  * Running a function on `axis 0` returns a result with the same number of values as columns in the original DataFrame; the converse applies to `axis 1`.
  * Calculating `df.mean()` averages down each column (`axis=0`), whereas `df.mean(axis=1)` averages across columns for each row.
* **DataFrame vs. Series:**
  * Selecting a single column of data in a DataFrame produces a **Pandas Series** (1D) rather than a **DataFrame** (2D)—for example, `df["Polar Surface Area"].shape` returns `(1128,)`.
  * Calling `df["Polar Surface Area"].mean()` returns the mean across all 1,128 values (`34.87288120567376`).
  * Knowing and understanding the difference between a DataFrame and a Series matters because they share many functions while having some functions specific to one or the other.

```python
df.mean()
df.mean(axis=1)
df[["smiles", "Compound ID"]].apply(len, axis=1)
df["Polar Surface Area"].mean()
df["Polar Surface Area"].shape
```

### Key Points
* Pandas is used to examine, process, and analyze tabular data.
* Pandas has many useful features that allow easy data manipulation and extraction.
