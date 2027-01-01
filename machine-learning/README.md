# Machine Learning — Data Preprocessing & Feature Engineering

Structured Jupyter notebooks, datasets, notes, and saved pipeline artifacts covering data collection, exploratory data analysis, preprocessing, transformations, missing value handling, and feature engineering.

---

## Folder Structure

```text
machine-learning/
├── 01_data_preprocessing/
│   ├── 01_working_with_csv.ipynb
│   ├── 02_json.ipynb
│   ├── 03_api_to_dataframe.ipynb
│   ├── 04_web_scraping.ipynb
│   ├── 05_automated_eda.ipynb
│   ├── 06_Standardization.ipynb
│   ├── 07_Normalization.ipynb
│   ├── 08_ordinal_encoding.ipynb
│   ├── 09_hot_encoding.ipynb
│   ├── 10_column_transformer.ipynb
│   ├── 11_Function_Transformer.ipynb
│   ├── 12_Power_Transformer.ipynb
│   ├── 13_binning.ipynb
│   ├── 14_mixed_variables.ipynb
│   ├── 15_missing_data.ipynb
│   ├── 16_missing_indicator.ipynb
│   ├── pipeline.ipynb
│   ├── feature_engineering.md
│   ├── titanic_report.html
│   ├── datasets/
│   │   ├── books.csv
│   │   ├── cars.csv
│   │   ├── concrete_data.csv
│   │   ├── covid.csv
│   │   ├── customer.csv
│   │   ├── data.csv
│   │   ├── data.tsv
│   │   ├── emp.csv
│   │   ├── employees.json
│   │   ├── house.csv
│   │   ├── products.csv
│   │   ├── student.csv
│   │   └── train.csv
│   └── models/
│       └── pipe.pkl
├── 02_feature_engineering/
│   ├── 01_knn_imputer.ipynb
│   └── datasets/
└── README.md
```

---

## 01. [Data Preprocessing](01_data_preprocessing/)

End-to-end notebooks covering data ingestion, automated profiling, scaling, encoding, distribution transforms, discretization, mixed variables, missing data, and scikit-learn pipelines. All notebook dataset paths point to `datasets/` and serialized pipelines point to `models/`.

| # | Notebook | Topics Covered | Dataset / Output |
| --- | --- | --- | --- |
| 01 | [01_working_with_csv.ipynb](01_data_preprocessing/01_working_with_csv.ipynb) | Reading CSV/TSV/semicolon files (`sep`), URL loading, `nrows`, `encoding`, `chunksize`, and Pandas loading options. | `emp.csv`, `data.csv`, `data.tsv`, `student.csv` |
| 02 | [02_json.ipynb](01_data_preprocessing/02_json.ipynb) | Loading nested JSON into DataFrames and working with SQL via SQLAlchemy. | `employees.json` |
| 03 | [03_api_to_dataframe.ipynb](01_data_preprocessing/03_api_to_dataframe.ipynb) | Fetching JSON from REST APIs with `requests`, handling pagination, and exporting to CSV. | `products.csv` |
| 04 | [04_web_scraping.ipynb](01_data_preprocessing/04_web_scraping.ipynb) | Web scraping with `requests` and `BeautifulSoup` and saving structured output to CSV. | `books.csv` |
| 05 | [05_automated_eda.ipynb](01_data_preprocessing/05_automated_eda.ipynb) | Generating an automated HTML profiling report (`ProfileReport`). | [titanic_report.html](01_data_preprocessing/titanic_report.html) |
| 06 | [06_Standardization.ipynb](01_data_preprocessing/06_Standardization.ipynb) | Feature scaling and standardization using `StandardScaler` (mean = 0, std = 1). | Built-in / synthetic data |
| 07 | [07_Normalization.ipynb](01_data_preprocessing/07_Normalization.ipynb) | Normalization and scaling (`MinMaxScaler`, comparison & visualization) on the Wine dataset. | `sklearn.datasets.load_wine` |
| 08 | [08_ordinal_encoding.ipynb](01_data_preprocessing/08_ordinal_encoding.ipynb) | Encoding ordered categorical features using `OrdinalEncoder`. | `customer.csv` |
| 09 | [09_hot_encoding.ipynb](01_data_preprocessing/09_hot_encoding.ipynb) | Nominal categorical encoding (`OneHotEncoder`) and handling high-cardinality categories. | `cars.csv` |
| 10 | [10_column_transformer.ipynb](01_data_preprocessing/10_column_transformer.ipynb) | Applying `SimpleImputer`, `OrdinalEncoder`, and `OneHotEncoder` together with `ColumnTransformer`. | `covid.csv` |
| 11 | [11_Function_Transformer.ipynb](01_data_preprocessing/11_Function_Transformer.ipynb) | Custom and logarithmic transformations using `FunctionTransformer` with Logistic Regression & Decision Tree. | `train.csv` |
| 12 | [12_Power_Transformer.ipynb](01_data_preprocessing/12_Power_Transformer.ipynb) | Box-Cox and Yeo-Johnson transformations using `PowerTransformer` evaluated with Linear Regression (`r2_score`). | `concrete_data.csv` |
| 13 | [13_binning.ipynb](01_data_preprocessing/13_binning.ipynb) | Discretization and binning using `KBinsDiscretizer` and `Binarizer`. | `train.csv` |
| 14 | [14_mixed_variables.ipynb](01_data_preprocessing/14_mixed_variables.ipynb) | Extracting numeric and categorical components from mixed-type columns (e.g. Titanic `Ticket`). | `train.csv` |
| 15 | [15_missing_data.ipynb](01_data_preprocessing/15_missing_data.ipynb) | Inspecting missing values and Complete Case Analysis (CCA) for columns with `< 5%` missing data. | `train.csv` |
| 16 | [16_missing_indicator.ipynb](01_data_preprocessing/16_missing_indicator.ipynb) | Random sample imputation and `MissingIndicator` with `SimpleImputer` and Logistic Regression. | `house.csv` |
| — | [pipeline.ipynb](01_data_preprocessing/pipeline.ipynb) | End-to-end scikit-learn `Pipeline` (`SimpleImputer`, `OneHotEncoder`, `MinMaxScaler`, `SelectKBest`), cross-validation, and saving the pipeline with `pickle`. | `train.csv`, `models/pipe.pkl` |

### Additional Files in `01_data_preprocessing/`
- [feature_engineering.md](01_data_preprocessing/feature_engineering.md) — Short conceptual notes on feature scaling, Standardization, and Normalization (`MinMaxScaler`).
- [titanic_report.html](01_data_preprocessing/titanic_report.html) — Saved profiling report generated by [05_automated_eda.ipynb](01_data_preprocessing/05_automated_eda.ipynb).
- `datasets/` — All CSV, TSV, and JSON files referenced by the preprocessing notebooks.
- `models/` — Serialized pipeline artifact (`pipe.pkl`, ignored by the repo root `.gitignore` pattern `*.pkl`).

---

## 02. [Feature Engineering](02_feature_engineering/)

| # | Notebook | Status / Topic |
| --- | --- | --- |
| 01 | [01_knn_imputer.ipynb](02_feature_engineering/01_knn_imputer.ipynb) | Placeholder notebook for KNN Imputer (`KNNImputer`). |

- `datasets/` — Dedicated folder for datasets used by feature engineering notebooks.

---

## Setup & Usage

1. Install the required packages:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn scipy requests beautifulsoup4 sqlalchemy jupyter
   ```
   *(For [05_automated_eda.ipynb](01_data_preprocessing/05_automated_eda.ipynb), also install the profiling library imported as `data_profiling`.)*

2. Open any notebook in VS Code or Jupyter Notebook and run it with its containing folder (`01_data_preprocessing/` or `02_feature_engineering/`) as the working directory so relative paths to `datasets/` and `models/` resolve correctly.
