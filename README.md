# Python Libraries

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

A practical collection of Jupyter notebooks on **NumPy**, **Pandas** and **Matplotlib**. Every notebook explains the concept, shows the syntax, lists the important parameters in tables, and finishes with hands-on examples you can run and change.

## Contents

- [Notebooks](#notebooks)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Purpose](#purpose)

## Notebooks

| No. | Library | Focus | Notebook |
|---|---|---|---|
| 01 | NumPy | Numerical computing and array operations | [`Numpy.ipynb`](01-Numpy/Numpy.ipynb) |
| 02 | Pandas | Data manipulation, cleaning and transformation | [`Pandas.ipynb`](02-Pandas/Pandas.ipynb) |
| 03 | Matplotlib | Data visualization and chart customization | [`Matplotlib.ipynb`](03-Matplotlib/Matplotlib.ipynb) |

### 01. NumPy

Learn fast numerical computing with arrays, from creating them to doing linear algebra.

- Array creation and initialization
- Array attributes and data types
- Indexing and slicing
- Reshaping and array manipulation
- Broadcasting and vectorization
- Mathematical and statistical operations
- Sorting and searching
- Conditional selection and filtering
- Handling missing values
- Matrix operations and linear algebra

### 02. Pandas

Learn to load, clean, reshape and analyse data with Series and DataFrames.

- Series and DataFrame creation
- Data selection using `loc` and `iloc`
- Data retrieval and inspection
- Aggregation and `groupby` operations
- Statistical functions
- Handling missing values and duplicates
- Modifying and transforming values
- Merging, joining and concatenation
- Sorting and filtering
- Data type conversion
- String operations
- Date and time operations
- Importing and exporting data

### 03. Matplotlib

Learn to turn data into clear charts and to customize every part of them.

- Figure creation and formatting
- Line charts
- Scatter plots
- Vertical and horizontal bar charts
- Grouped and stacked bar charts
- Pie and donut charts
- Histograms and bin selection
- Box plots
- Labels and annotations
- Axis formatting and legends
- Subplots and multiple charts
- Saving figures

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical computing |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive development |

## Getting Started

**Prerequisite:** Python 3.10 or newer. The Matplotlib notebook uses features of Matplotlib 3.10 and later.

**1. Clone the repository**

```bash
git clone https://github.com/Gadam-VishnuYadav/Python-Libraries.git
cd Python-Libraries
```

**2. (Recommended) Create a virtual environment**

```bash
python -m venv venv
source venv/bin/activate      # on Windows: venv\Scripts\activate
```

**3. Install the required libraries**

```bash
pip install numpy pandas matplotlib notebook
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open any notebook from the folders below and run the cells from top to bottom.

## Repository Structure

```text
Python-Libraries/
│
├── 01-Numpy/
│   └── Numpy.ipynb
│
├── 02-Pandas/
│   └── Pandas.ipynb
│
├── 03-Matplotlib/
│   └── Matplotlib.ipynb
│
└── README.md
```

## Purpose

This repository is a structured learning resource for understanding essential Python libraries. Each topic combines a clear explanation, the syntax with its parameters, and practical examples, so you learn by doing.
