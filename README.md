# Classical Machine Learning: Classification and Regression

## Overview

Two supervised-learning studies using scikit-learn:

- K-nearest-neighbours classification of simulated gamma-ray and hadron events.
- Linear, Ridge and Lasso regression for California housing values.

## Technical highlights

- Train/validation/test splitting and model selection over odd `k` values.
- Accuracy, precision, recall, F1 score and confusion-matrix evaluation.
- MAE/MSE comparison of linear and regularised regression models.
- pandas, NumPy, Matplotlib and scikit-learn.

## Repository structure

- `notebooks/knn_magic.ipynb` — KNN classification workflow.
- `notebooks/california_housing_regression.ipynb` — regression comparison.
- `data/README.md` — data sources and local setup.

## Run locally

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Place the required files in `data/raw/` as described in `data/README.md`; data is excluded from version control.

