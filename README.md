# Machine Learning

Hands-on Jupyter notebooks, datasets, cheat sheets, and a starter ML project covering the core Python data science and machine learning workflow—from **NumPy** and **Pandas** fundamentals to **data visualization** and a **binary classification model** built with scikit-learn.

---

## Repository Structure

```text
machine-learning/
├── Numpy/
│   ├── phase-1.ipynb
│   ├── phase-2.ipynb
│   ├── phase3_.ipynb
│   └── README.md
├── Pandas/
│   ├── 01_panda.ipynb
│   ├── 02_csv.ipynb
│   ├── 03_EDA.ipynb
│   ├── 04_selection.ipynb
│   ├── 05_filtering_sorting.ipynb
│   ├── 06_missing_values.ipynb
│   ├── 07_duplicates.ipynb
│   ├── 08_data_types.ipynb
│   ├── 09_groupby.ipynb
│   ├── 10_merge_concat.ipynb
│   ├── 11_feature_engineering.ipynb
│   ├── 12_data_cleaning_project.ipynb
│   ├── emp.csv
│   ├── employees_new.csv
│   ├── cleaned_data.csv
│   ├── unique_employees.csv
│   ├── final_cleaned_employees.csv
│   ├── Revision.txt
│   ├── requirements.txt
│   └── README.md
├── Data_Visualization/
│   ├── 01_matplotlib.ipynb
│   ├── 02seaborn.ipynb
│   ├── emp.csv
│   └── salary_chart.png
├── Student Placement Prediction/
│   ├── placement.ipynb
│   ├── placement.csv
│   ├── model.pkl
│   ├── scaler.pkl
│   └── README.md
└── machine-learning/
    ├── 01_data_preprocessing/
    │   ├── 01_working_with_csv.ipynb ... 16_missing_indicator.ipynb
    │   ├── pipeline.ipynb
    │   ├── feature_engineering.md
    │   ├── titanic_report.html
    │   ├── datasets/
    │   └── models/
    ├── 02_feature_engineering/
    │   ├── 01_knn_imputer.ipynb
    │   └── datasets/
    └── README.md
```

---

## Modules

### 1. [NumPy](Numpy/)

Core NumPy array operations, indexing, performance comparisons, and a small business analytics example. See [Numpy/README.md](Numpy/README.md).

| Notebook | Topics Covered |
| --- | --- |
| [phase-1.ipynb](Numpy/phase-1.ipynb) | 1D/2D array creation, Python list vs NumPy multiplication & timing comparison (1M elements), `zeros` / `ones` / `full` / `random` / `arange`, vectors/matrices/tensors, properties (`shape`, `ndim`, `size`), and reshaping (`reshape`, `flatten`, `ravel`, `.T`). |
| [phase-2.ipynb](Numpy/phase-2.ipynb) | 1D & 2D slicing, sorting (`np.sort` along axes), boolean filtering & masking, fancy indexing vs `np.where()`, shape compatibility checks, stacking (`np.vstack`, `np.hstack`), and deleting elements (`np.delete`). |
| [phase3_.ipynb](Numpy/phase3_.ipynb) | Zomato restaurant sales analysis (2021–2024, 5 restaurants) using `np.sum`, `np.min`, `np.max`, `np.mean`, and `np.cumsum`, plotting average cumulative sales with Matplotlib, and vector math (addition, subtraction, element-wise multiplication, dot product, and angle between vectors in radians). |

### 2. [Pandas](Pandas/)

A progressive 12-notebook series covering data loading, exploration, cleaning, transformation, and an end-to-end messy dataset project. See [Pandas/README.md](Pandas/README.md).

| # | Notebook | Topics Covered |
| --- | --- | --- |
| 01 | [01_panda.ipynb](Pandas/01_panda.ipynb) | Creating DataFrames from dictionaries, inspecting `shape`, `ndim`, `size`, `columns`, and `dtypes`. |
| 02 | [02_csv.ipynb](Pandas/02_csv.ipynb) | Reading CSVs with `nrows`, `usecols`, and `index_col`; exporting with `to_csv(..., index=False)`. |
| 03 | [03_EDA.ipynb](Pandas/03_EDA.ipynb) | `head()`, `tail()`, `info()`, `describe()`, `nunique()`, `unique()`, and `value_counts()`. |
| 04 | [04_selection.ipynb](Pandas/04_selection.ipynb) | Single/multi-column selection and label vs position indexing with `loc` and `iloc`. |
| 05 | [05_filtering_sorting.ipynb](Pandas/05_filtering_sorting.ipynb) | Boolean indexing with `&`, `\|`, `~`, `isin()`, and sorting with `sort_values()`. |
| 06 | [06_missing_values.ipynb](Pandas/06_missing_values.ipynb) | Detecting nulls (`isnull().sum()`, percentage missing), `dropna()` (`axis`, `subset`), and imputation with constant, mean, median, and mode. |
| 07 | [07_duplicates.ipynb](Pandas/07_duplicates.ipynb) | Detecting duplicates with `duplicated()`, removing with `drop_duplicates()` (`keep`, `subset`), and resetting the index. |
| 08 | [08_data_types.ipynb](Pandas/08_data_types.ipynb) | Type conversion with `astype()`, handling invalid numbers with `pd.to_numeric(..., errors="coerce")`, and parsing dates with `pd.to_datetime()` + `.dt` accessors. |
| 09 | [09_groupby.ipynb](Pandas/09_groupby.ipynb) | Grouping by category and aggregating (`mean`, `sum`, `max`, `min`, `median`, `count`). |
| 10 | [10_merge_concat.ipynb](Pandas/10_merge_concat.ipynb) | Joining DataFrames (`inner`, `left`, `right`, `outer` merges) and concatenating with `pd.concat()`. |
| 11 | [11_feature_engineering.ipynb](Pandas/11_feature_engineering.ipynb) | Derived columns, renaming/dropping columns & rows, `apply()`, `map()`, conditional columns with `np.where()`, string cleaning (`.str.strip()`, `.str.lower()`, `.str.title()`, `.replace()`), and one-hot encoding (`pd.get_dummies()`). |
| 12 | [12_data_cleaning_project.ipynb](Pandas/12_data_cleaning_project.ipynb) | End-to-end messy employee dataset pipeline: EDA → type coercion → string cleaning → deduplication → missing value imputation → feature engineering (`Annual_Salary`, `Is_Senior`) → grouped analysis → one-hot encoding → export. |

**Supporting files in `Pandas/`:**
- [Revision.txt](Pandas/Revision.txt) — Quick Pandas revision cheat sheet covering loading, EDA, selection, missing values, duplicates, data types, grouping/merging, and feature engineering.
- [requirements.txt](Pandas/requirements.txt) — Pinned versions for `pandas`, `numpy`, `ipykernel`, `openpyxl`, and `seaborn`.
- **CSV datasets & outputs:** `emp.csv` (8 rows: Name, Age, Experience, Salary, City), `employees_new.csv`, `cleaned_data.csv`, `unique_employees.csv`, and `final_cleaned_employees.csv`.

### 3. [Data Visualization](Data_Visualization/)

Hands-on notebooks for exploratory and statistical plotting using the sample employee dataset ([emp.csv](Data_Visualization/emp.csv)).

| Notebook | Topics Covered |
| --- | --- |
| [01_matplotlib.ipynb](Data_Visualization/01_matplotlib.ipynb) | Line plots (with styling & grid), vertical/horizontal bar charts, scatter plots, histograms & bins, bar chart vs histogram comparison, box plots, pie charts, figure sizing, plotting from Pandas DataFrames, and saving high-DPI figures (`savefig`). |
| [02seaborn.ipynb](Data_Visualization/02seaborn.ipynb) | `set_theme()`, `scatterplot` (with `hue`), `countplot`, `barplot`, `histplot` (with KDE), `kdeplot`, `boxplot`, `pairplot`, correlation matrix & `heatmap`, correlation guide, `regplot`, and a Matplotlib vs Seaborn comparison. |

- **Saved output:** [salary_chart.png](Data_Visualization/salary_chart.png) (300 DPI scatter plot of Experience vs Salary).

### 4. [Student Placement Prediction](Student%20Placement%20Prediction/)

A supervised **binary classification** project that predicts whether a student will be placed (`1`) or not placed (`0`) based on `cgpa` and `iq`. See [Student Placement Prediction/README.md](Student%20Placement%20Prediction/README.md).

**Workflow in [placement.ipynb](Student%20Placement%20Prediction/placement.ipynb):**
1. **Load & Preprocess:** Load [placement.csv](Student%20Placement%20Prediction/placement.csv) (100 rows, balanced 50 placed / 50 not placed; no missing values) and drop the `Unnamed: 0` index column.
2. **EDA:** Inspect distributions (`info()`, `describe()`, `value_counts()`) and visualize `cgpa` vs `iq` colored by placement.
3. **Train/Test Split:** 90/10 split (`test_size=0.1`, `random_state=42` → 90 train, 10 test).
4. **Feature Scaling:** Standardize features with `StandardScaler` (`fit_transform` on train, `transform` on test).
5. **Model Training & Evaluation:** Fit scikit-learn `LogisticRegression`, evaluate with `accuracy_score`, and plot the decision boundary with `mlxtend.plotting.plot_decision_regions`.
6. **Inference & Probabilities:** Predict placement class and class probabilities (`predict_proba`) for a new student.
7. **Serialization:** Save and reload the trained model ([model.pkl](Student%20Placement%20Prediction/model.pkl)) and scaler ([scaler.pkl](Student%20Placement%20Prediction/scaler.pkl)) using `pickle`.

| Detail | Value |
| --- | --- |
| Features | `cgpa`, `iq` |
| Target | `placement` (`1` = Placed, `0` = Not Placed) |
| Model | `LogisticRegression` (with `StandardScaler`) |
| Test Accuracy (10 samples) | **80.0%** |
| Sample Prediction (`cgpa=7.5`, `iq=120`) | **Placed** (`98.59%` Placed / `1.41%` Not Placed) |

### 5. [Data Preprocessing & Feature Engineering (`machine-learning/`)](machine-learning/)

Structured notebooks for data ingestion, automated EDA, scaling, encoding, distribution transforms, missing data, scikit-learn pipelines, and feature engineering. See [machine-learning/README.md](machine-learning/README.md) for the full table and dataset mapping.

- **[01_data_preprocessing/](machine-learning/01_data_preprocessing/)** — 16 numbered notebooks (`01_working_with_csv.ipynb` through `16_missing_indicator.ipynb`), [pipeline.ipynb](machine-learning/01_data_preprocessing/pipeline.ipynb), [feature_engineering.md](machine-learning/01_data_preprocessing/feature_engineering.md), [titanic_report.html](machine-learning/01_data_preprocessing/titanic_report.html), plus organized `datasets/` and `models/` folders.
- **[02_feature_engineering/](machine-learning/02_feature_engineering/)** — [01_knn_imputer.ipynb](machine-learning/02_feature_engineering/01_knn_imputer.ipynb) (placeholder) and a dedicated `datasets/` folder.

---

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YashRajNegi/machine-learning.git
   cd machine-learning
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # Windows
   .\venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   # Core packages pinned in Pandas/requirements.txt
   pip install -r Pandas/requirements.txt

   # Additional packages used in NumPy, Data_Visualization, Placement, and Preprocessing notebooks
   pip install matplotlib scikit-learn scipy mlxtend requests beautifulsoup4 sqlalchemy jupyter
   ```

---

## Usage

Open the notebooks in VS Code (selecting the `venv` kernel) or launch Jupyter Notebook from the repository root:

```bash
jupyter notebook
```

> **Note:** Several notebooks load CSVs and `.pkl` files via relative paths (e.g. `emp.csv`, `placement.csv`, `model.pkl`). Run each notebook with its own folder as the working directory (default behavior in Jupyter and VS Code).

### Quick Inference with the Saved Placement Model

Run from inside `Student Placement Prediction/`:

```python
import pickle
import pandas as pd

with open("model.pkl", "rb") as file:
    model = pickle.load(file)

with open("scaler.pkl", "rb") as file:
    scaler = pickle.load(file)

new_student = pd.DataFrame({"cgpa": [7.5], "iq": [120]})
scaled_student = scaler.transform(new_student)

prediction = model.predict(scaled_student)
probabilities = model.predict_proba(scaled_student)
print("Prediction:", "Placed" if prediction[0] == 1 else "Not Placed")
print(f"Confidence (Placed): {probabilities[0][1] * 100:.2f}%")
```
