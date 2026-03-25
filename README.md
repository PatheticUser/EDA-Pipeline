# 50 Startups — Multiple Linear Regression Pipeline

An end-to-end **Exploratory Data Analysis (EDA)** and **Multiple Linear Regression** pipeline built with Python, demonstrating how startup spending decisions influence profit.

---

## Dataset

| Column            | Description                                         |
| ----------------- | --------------------------------------------------- |
| `R&D Spend`       | Annual expenditure on Research & Development (USD)   |
| `Administration`  | Annual expenditure on Administration (USD)           |
| `Marketing Spend` | Annual expenditure on Marketing (USD)                |
| `State`           | Operating state (`California`, `Istanbul`, `Pakistan`) |
| `Profit`          | Annual profit — **target variable** (USD)            |

The dataset contains **50 records** and is stored in `50_startups_dataset.csv`.

---

## Project Structure

```
EDA Pipeline/
├── 50_startups_dataset.csv          # Raw dataset
├── 50_startups_mlr_notebook.ipynb   # Jupyter notebook (full pipeline)
├── pyproject.toml                   # Project metadata & dependencies
├── uv.lock                         # Locked dependency versions
└── README.md                       # This file
```

---

## Pipeline Overview

The notebook is organised into clearly separated, modular sections:

1. **Imports & Setup** — loads all required libraries.
2. **Data Loading** — reads the CSV and performs initial inspection (`head`, `info`, `describe`).
3. **Missing-Value & Duplicate Check** — verifies data quality.
4. **Univariate Analysis** — histograms for every numeric feature.
5. **Bivariate Analysis** — scatter plots of each feature vs. `Profit`.
6. **Correlation Analysis** — heatmap & ranking of feature correlations.
7. **Pair Plot** — full pair-wise relationship grid.
8. **Categorical Encoding** — one-hot encodes the `State` column (`drop_first=True`).
9. **Feature / Target Split** — separates `X` and `y`.
10. **Train / Test Split** — 80 / 20 split with `random_state=42`.
11. **Model Training** — fits `sklearn.linear_model.LinearRegression`.
12. **Prediction & Comparison** — actual vs. predicted table.
13. **Evaluation Metrics** — R², MAE, MSE, RMSE.
14. **Actual vs. Predicted Plot** — scatter with ideal-fit line.
15. **Residual Analysis** — scatter plot & histogram of residuals.
16. **Feature Importance** — coefficient bar chart.

---

## Key Results

| Metric                        | Value          |
| ----------------------------- | -------------- |
| **R² Score**                  | ≈ 0.90         |
| **Mean Absolute Error (MAE)** | ≈ 6 961        |
| **Root Mean Squared Error**   | ≈ 9 056        |

> **R&D Spend** is by far the strongest predictor of profit; **Administration** contributes marginally negatively, while **Marketing Spend** and the **State** dummies have smaller positive effects.

---

## Getting Started

### Prerequisites

* **Python ≥ 3.14**
* [**uv**](https://docs.astral.sh/uv/) (recommended package manager)

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd "EDA Pipeline"

# Create the virtual environment and install all dependencies
uv sync
```

### Running the Notebook

```bash
uv run jupyter notebook 50_startups_mlr_notebook.ipynb
```

Or open it directly in **VS Code / JupyterLab**.

---

## Dependencies

Defined in `pyproject.toml`:

| Package        | Purpose                              |
| -------------- | ------------------------------------ |
| `jupyter`      | Notebook interface                   |
| `pandas`       | Data manipulation                    |
| `numpy`        | Numerical computing                  |
| `matplotlib`   | Plotting                             |
| `seaborn`      | Statistical visualisation            |
| `scikit-learn` | ML model, metrics, train/test split  |

---

## License

This project is provided for educational purposes and submitted by Muhammad Rameez ;)