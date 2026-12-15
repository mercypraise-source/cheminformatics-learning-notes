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


# Step 2: Examining the Data
# Once pd.read_csv() runs, the loaded table is stored in a variable named df,
# which is a Pandas DataFrame with built-in methods for inspection:

# Previewing rows (.head()): Displays the first 5 rows (e.g., showing columns like Compound ID, Minimum Degree, Molecular Weight, etc.).
df.head()

# Checking columns & data types (.info()): Shows column names, non-null counts, and data types (dtypes).
# Pandas automatically assigns data types based on column contents, and this DataFrame has 1,128 values in each column:
#   - dtypes: float64(4), int64(4), object(2)
#   - int64: Integer (whole) numbers, such as Minimum Degree or Number of Rings. (64 refers to 64-bit computer memory and is not critical for day-to-day work here.)
#   - float64: Floating-point (decimal) numbers, such as Molecular Weight and log solubility.
#   - object: Non-numeric data or text (strings or mixed entries), such as Compound ID and smiles strings.
#   - Why data types matter for ML: Machine learning models only read numbers, so object columns must be converted into numerical descriptors or molecular fingerprints first.
df.info()

# Summary statistics (.describe()): Computes statistics across columns with molecules, returning results only for numeric columns (int64 and float64) rather than object columns.
df.describe()

# Dimensions (.shape): Returns (num_rows, num_columns)—here (1128, 10).
df.shape

# Step 3: Accessing Data
# Pandas allows access to information in a DataFrame using both data indexes and names.
# Each DataFrame has an index (rows) and columns. Column names appear in bold at the top in .head(),
# and row names are listed in bold on the left.

# Accessing with row and column numbers (.iloc):
# Access a particular row and column using .iloc followed by square brackets and row/column numbers.
# If you only put one number, it is assumed to be the row number.
df.iloc[35]      # Gets row number 35
df.iloc[35, :3]  # Specify columns by adding a second number/slice to the indexing

# Inspecting & renaming index and column names:
df.index
df.columns
# Some column names are very long, so you can rename them to make accessing data more convenient:
df.rename(columns={"old_name": "new_name"}, inplace=True)

# Accessing with names (.loc and column brackets):
# Because index names here are numbers, .loc looks similar to .iloc for rows, and can also use column names:
df.loc[35]
df.loc[35, "smiles"]

# Pull a single column or several columns using column names:
df["Compound ID"]
df[["Compound ID", "smiles"]]

# Step 4: Filtering & Sorting Data

# Filtering Data (two ways typically done):
# Method 1: First establish where something is true within a DataFrame (boolean mask), then use that to filter:
df["Polar Surface Area"] > 17
df[df["Polar Surface Area"] > 17]

# Method 2: Using the pandas .query() function. Write the query as a string;
# if your column has a space, surround it with backticks (`):
df.query("`Polar Surface Area` > 17")

# Sorting Data (.sort_values()):
# Sort data using sort_values(). By default, values are sorted from lowest to highest and a sorted DataFrame is returned.
# If you include more than one column name, it sorts by the first column, then breaks ties with the second.
df_sorted = df.sort_values(["Number of H-Bond Donors", "Molecular Weight"])
df_sorted.head()

# In a sorted DataFrame, .loc and .iloc do NOT return the same values with the same number:
df_sorted.loc[934]   # Looks up row with index label 934
df_sorted.iloc[934]  # Gets row at position 934 in the sorted DataFrame

# Step 5: Performing Operations on Multiple Cells & Functions

# Broadcasting:
# Pandas DataFrames have broadcasting: adding, subtracting, multiplying, or dividing on a column or DataFrame
# can be done all at once instead of writing a for loop.
# Example: Expressing Polar Surface Area in nm^2 instead of A^2 by dividing by 100, and saving as a new column:
df["Polar Surface Area"] / 100
df["Polar Surface Area (nm^2)"] = df["Polar Surface Area"] / 100

# You can also add, subtract, or multiply two columns with one another (e.g., predicted vs. measured solubility):
df["ESOL solubility (mol/L)"] - df["measured solubility (mol/L)"]

# Understanding Exercise:
# 1) Rewrite df.query("`Number of H-Bond Donors` > 3") using the mask syntax for filtering data:
df[df["Number of H-Bond Donors"] > 3]

# 2) Save the difference between predicted and measured solubility in a column named difference:
df["difference"] = df["ESOL solubility (mol/L)"] - df["measured solubility (mol/L)"]

# The .applymap() method:
# Sometimes operations cannot be achieved with broadcasting. To perform an operation on every cell of a DataFrame subset,
# use .applymap()—for example, len (which works on strings) or a custom function:
df[["smiles", "Compound ID"]].applymap(len)

def count_carbons(smiles):
    return smiles.count("C")

df[["smiles", "Compound ID"]].applymap(count_carbons)

# The .apply() method (for rows, columns, or a single column):
# Used to apply a function to rows or columns of a DataFrame, or to every value when used on a single column:
df["Compound ID"].apply(len)
df[["smiles", "Compound ID"]].apply(len)

# Step 6: Axes, Shapes, and DataFrame vs. Series

# Axes and Shapes:
# Most functions in pandas can be used on either rows or columns using the keyword axis.
# By default, axis is 0 (rows), running down the DataFrame; axis 1 runs across the columns.
# (Compare with .iloc[row, col], where element 0 is row / axis 0 and element 1 is column / axis 1.)

df.mean()                        # axis=0 by default: average down each column
df.mean(axis=1)                  # axis=1: average across columns for each row
df[["smiles", "Compound ID"]].apply(len, axis=1)

# Selecting a single column returns a 1D Pandas Series (shape (1128,)) rather than a DataFrame:
df["Polar Surface Area"].mean()  # Returns 34.87288120567376 across all 1,128 values
df["Polar Surface Area"].shape   # (1128,)

# Key Points:
# - Pandas is used to examine, process, and analyze tabular data.
# - Pandas has many useful features that allow easy data manipulation and extraction.
