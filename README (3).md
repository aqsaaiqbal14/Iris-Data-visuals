# Iris Dataset — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-green?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-teal)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## Task Objective

Perform Exploratory Data Analysis (EDA) on the classic **Iris dataset** using Python. The goal is to understand the dataset structure, summarize it statistically, and visualize patterns using **matplotlib** and **seaborn**.

---

## Skills Practiced

| Skill | What Was Done |
|---|---|
| **Data Loading & Inspection** | Loaded dataset, checked shape, columns, data types, missing values |
| **Basic Data Summarization** | Used `.describe()`, `.value_counts()`, `.groupby()` mean |
| **Visualization** | Created Scatter Plot, Histogram, and Box Plot |

---

##  Dataset Description

| Property | Detail |
|---|---|
| **Name** | Iris Dataset |
| **Total Samples** | 150 flowers |
| **Features** | sepal_length, sepal_width, petal_length, petal_width |
| **Target Classes** | 3 species — setosa, versicolor, virginica |
| **Samples per Class** | 50 each (perfectly balanced) |
| **Missing Values** | None |
| **Source** | `sklearn.datasets.load_iris()` |

---

##  Files in This Repository

| File | Description |
|---|---|
| `iris_eda.ipynb` | Jupyter Notebook with all steps and chart outputs |
| `README.md` | This file — project summary |

---

##  My Approach

### Step 1 — Load the Dataset
Loaded the Iris dataset from `sklearn.datasets` and converted it into a **pandas DataFrame** with proper column names and species labels.

### Step 2 — Inspect the Data
Checked `.shape`, `.columns`, `.dtypes`, `.head()` and confirmed **zero missing values** across all columns.

### Step 3 — Summarize the Data
- Used `.describe()` to get min, max, mean, and standard deviation
- Used `.value_counts()` to confirm equal class distribution
- Used `.groupby('species').mean()` to compare average measurements per species

### Step 4 — Visualize the Data
Created 3 visualizations to explore patterns:
- **Scatter Plot** — relationship between petal length and petal width
- **Histogram** — distribution of all 4 features across species
- **Box Plot** — spread, range, and outliers per species

---

##  Visualizations Created

### Scatter Plot
- Plotted **petal length vs petal width** colored by species
- Setosa forms a clearly separate cluster from versicolor and virginica
- Shows petal features are strong separators between species

###  Histogram
- Shows how each of the 4 features is distributed across all 3 species
- Petal length shows **3 clearly distinct peaks** — one per species
- Sepal width follows a roughly normal distribution

###  Box Plot
- Compares the spread and outliers of each feature side by side per species
- Setosa consistently shows the **smallest petal values**
- Virginica has the **widest spread** across features

---

##  Key Insights

1. **Petal features** (length & width) separate species far better than sepal features
2. **Setosa** is always clearly distinct and easiest to identify
3. **Versicolor and Virginica** overlap slightly in sepal measurements
4. The dataset is **perfectly balanced** — 50 samples per species
5. **No missing values** — the dataset is clean with no preprocessing needed
6. **Petal length** is the single most informative feature for classification



---

 Data Science Internship — Task 1
