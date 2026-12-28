# Student Placement Prediction

A supervised **binary classification** project that predicts whether a student will get placed based on two input features: **CGPA** and **IQ**.

- **Target Output:** `1` (Placed) or `0` (Not Placed)
- **Algorithm:** Logistic Regression (`scikit-learn`) with `StandardScaler` feature scaling

---

## Project Structure

```text
Student Placement Prediction/
├── placement.ipynb   # End-to-end notebook: EDA, training, evaluation, visualization, and serialization
├── placement.csv     # Dataset (100 student records)
├── model.pkl         # Serialized Logistic Regression model (pickle)
├── scaler.pkl        # Serialized StandardScaler (pickle)
└── README.md
```

---

## Dataset Overview

Source: [placement.csv](placement.csv)

- **Raw shape:** `100` rows × `4` columns (`Unnamed: 0`, `cgpa`, `iq`, `placement`)
- **After preprocessing:** `100` rows × `3` columns (drops the `Unnamed: 0` index column)
- **Missing values:** None (`100` non-null entries in every column)
- **Class balance:** `50` Placed (`1`), `50` Not Placed (`0`)

| Feature | Type | Mean | Std | Min | Median (50%) | Max |
| --- | --- | --- | --- | --- | --- | --- |
| `cgpa` | `float64` | 5.991 | 1.144 | 3.3 | 6.0 | 8.5 |
| `iq` | `float64` | 123.58 | 39.944 | 37.0 | 127.5 | 233.0 |
| `placement` (target) | `int64` | 0.50 | 0.503 | 0 | 0.5 | 1 |

---

## Workflow

Implemented step by step in [placement.ipynb](placement.ipynb):

```text
placement.csv (100 x 4)
        ↓
Drop index column ("Unnamed: 0") & inspect data
        ↓
EDA: info(), describe(), value_counts(), CGPA vs IQ scatter plot
        ↓
Train/Test Split (90 train / 10 test, random_state=42)
        ↓
StandardScaler (fit_transform on X_train, transform on X_test)
        ↓
Train LogisticRegression model
        ↓
Evaluate (accuracy_score) & plot decision boundary (mlxtend)
        ↓
Predict new student + probabilities (predict / predict_proba)
        ↓
Serialize model & scaler with pickle (model.pkl, scaler.pkl)
```

1. **Preprocessing:** Removes the redundant `Unnamed: 0` column and splits features (`X = cgpa, iq`) from the target (`y = placement`).
2. **EDA:** Visualizes `cgpa` vs `iq` colored by `placement` using Matplotlib's `coolwarm` colormap.
3. **Train-Test Split:** `train_test_split(X, Y, test_size=0.1, random_state=42)` → `90` training samples, `10` test samples.
4. **Feature Scaling:** Fits `StandardScaler` on `X_train` only, then transforms both `X_train` and `X_test` to avoid data leakage.
5. **Model Training:** Trains scikit-learn's `LogisticRegression()` classifier on the scaled training set.
6. **Evaluation:** Compares predictions against test labels using `accuracy_score`.
7. **Decision Boundary:** Plots the learned classification boundary over the scaled training features using `mlxtend.plotting.plot_decision_regions`.
8. **Inference & Serialization:** Demonstrates prediction and class probabilities for a new student, then saves and reloads both `clf` (`model.pkl`) and `scaler` (`scaler.pkl`) with Python's built-in `pickle` module.

---

## Results

| Metric / Check | Result |
| --- | --- |
| Test Accuracy (10 samples) | **80.0%** (`0.8`) |
| Actual (`y_test`) | `[1, 1, 1, 1, 1, 0, 0, 0, 1, 1]` |
| Predicted (`y_pred`) | `[1, 1, 1, 0, 1, 0, 0, 0, 0, 1]` |
| Sample Input (`cgpa=7.5`, `iq=120`) | **Placed** (`1`) |
| Sample Probabilities | Placed: **98.59%** \| Not Placed: **1.41%** |

> **Note:** With only 10 samples in the test set (`test_size=0.1` on 100 rows), each prediction shifts accuracy by 10%.

---

## Setup & Installation

1. Create and activate a virtual environment (optional):
   ```bash
   python -m venv venv
   # Windows
   .\venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

2. Install the required packages:
   ```bash
   pip install numpy pandas matplotlib scikit-learn mlxtend jupyter
   ```

---

## Usage

### Run the Notebook

From inside `Student Placement Prediction/`:

```bash
jupyter notebook placement.ipynb
```

Or open `placement.ipynb` in VS Code and run all cells using your Python environment kernel.

### Make Predictions with the Saved Model

Run from inside `Student Placement Prediction/` so the relative paths resolve correctly:

```python
import pickle
import pandas as pd

# Load saved model and scaler
with open("model.pkl", "rb") as file:
    model = pickle.load(file)

with open("scaler.pkl", "rb") as file:
    scaler = pickle.load(file)

# Prepare a new student record
new_student = pd.DataFrame({
    "cgpa": [7.5],
    "iq": [120]
})

# Scale input and predict
scaled_student = scaler.transform(new_student)
prediction = model.predict(scaled_student)
probabilities = model.predict_proba(scaled_student)

print("Prediction:", "Placed" if prediction[0] == 1 else "Not Placed")
print(f"Not Placed: {probabilities[0][0] * 100:.2f}%")
print(f"Placed:     {probabilities[0][1] * 100:.2f}%")
```
