# Pandas Practice & Data Cleaning

A collection of Jupyter notebooks, sample CSV datasets, and a cheat sheet covering core Pandas workflows from loading data to an end-to-end data cleaning project.

## Notebooks

| # | File | Topic |
|---|---|---|
| 01 | `01_panda.ipynb` | Pandas basics (creating DataFrames from a dictionary) |
| 02 | `02_csv.ipynb` | Reading and writing CSV files |
| 03 | `03_EDA.ipynb` | Exploratory Data Analysis (`head`, `shape`, `info`, `describe`, `value_counts`) |
| 04 | `04_selection.ipynb` | Label and position selection (`loc` / `iloc`) |
| 05 | `05_filtering_sorting.ipynb` | Conditional filtering and sorting |
| 06 | `06_missing_values.ipynb` | Handling missing values (`isnull`, `dropna`, `fillna`) |
| 07 | `07_duplicates.ipynb` | Detecting and removing duplicates |
| 08 | `08_data_types.ipynb` | Type conversion (`astype`, `to_numeric`, `to_datetime`) |
| 09 | `09_groupby.ipynb` | Grouping and aggregations |
| 10 | `10_merge_concat.ipynb` | Merging and concatenating DataFrames |
| 11 | `11_feature_engineering.ipynb` | Renaming, creating/transforming features, and encoding |
| 12 | `12_data_cleaning_project.ipynb` | End-to-end messy employee dataset cleaning project |

## Other Files

- `Revision.txt` — Quick Pandas revision cheat sheet
- Sample & output CSVs: `emp.csv`, `employees_new.csv`, `cleaned_data.csv`, `unique_employees.csv`, `final_cleaned_employees.csv`

## Setup

```bash
python -m venv venv
# Windows
.\venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
```

Open any `.ipynb` file in VS Code or Jupyter Notebook and select the `venv` kernel.
