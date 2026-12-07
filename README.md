# Insurance Cost Analysis and Regression

An exploratory machine learning project investigating factors associated with medical insurance charges and predicting charges with linear regression.

## Contents

- [Exploratory analysis and preprocessing](lesson%201/eda_cleaning.ipynb)
- [Supervised learning notebook](lesson%201/supervised.ipynb)
- `lesson 1/insurance.csv`: dataset used in the notebooks.

## Methods

- Descriptive statistics, missing-value checks, duplicate removal and exploratory visualization.
- Categorical encoding, BMI-derived features and numerical feature scaling.
- Pearson correlation and chi-square tests for exploratory feature analysis.
- Linear regression with a train/test split and R² and adjusted R² evaluation.

## Local setup

```bash
git clone https://github.com/sonixx02/ml.git
cd ml
python -m venv .venv
pip install -r requirements.txt
jupyter notebook
```

Activate the virtual environment before installing dependencies (on Windows PowerShell: `.venv\Scripts\Activate.ps1`; on macOS/Linux: `source .venv/bin/activate`). Open the notebooks inside the `lesson 1` directory so their relative CSV paths resolve.

## Limitations

These are exploratory notebooks, not a deployed predictive service. The original regression workflow performs scaling and feature selection before splitting the dataset, which can leak test information into training. Its evaluation should therefore not be interpreted as an unbiased estimate of generalization. The original integer conversions can also discard numerical precision. A clean evaluation should split first and fit preprocessing and any feature selection only on training data.

The dataset's original provenance is not documented in the repository. No claim is made about clinical suitability or insurance pricing decisions.
