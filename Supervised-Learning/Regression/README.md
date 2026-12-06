# Customer Spending Prediction — Regression

Predict October 2026 net customer spending (SAR) using ten historical June–September features.

## Methodology
80/20 customer split; median imputation and scaling where needed inside pipelines; repeated 5-fold cross-validation (5 repeats); hyperparameter tuning and held-out evaluation. October is used only as the target. Models: Linear Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVR and Dummy Regressor. Evaluation: R², MAE and RMSE.

## Run
Install with `python -m pip install -r requirements.txt`, then run `jupyter notebook`. Place authorized customer_profiles_challenge and customer_transactions_challenge CSVs in this folder or data/. Run all cells. Raw data and saved outputs are excluded from public publication.

## Limitations
Single target month, small sample, ambiguous duplicate shipping fees and unverified point-in-time availability.

Author: Shujan Almutairi | Tuwaiq Academy
