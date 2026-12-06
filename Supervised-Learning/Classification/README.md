# Customer Spending Prediction — Classification

Predict whether October 2026 net spending reaches SAR 250 from ten historical June–September features.

## Methodology
Stratified 80/20 customer split; repeated stratified five-fold CV (five repeats); median imputation and scaling within pipelines; October labels only. Models: Logistic Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVC, Gaussian Naive Bayes and a dummy baseline.

## Results
Random Forest was selected using mean training CV ROC-AUC (0.7345). Test ROC-AUC: 0.7510; accuracy: 61.90%; F1: 0.5789. KNN achieved the highest test accuracy (69.05%) and ROC-AUC (0.7632), but the test set was not used for model selection.

[View the notebook, aggregate results and charts](Customer_Spending_Classification.ipynb).

## Run locally
Install with `python -m pip install -r requirements.txt`, then run `jupyter notebook`. Place authorized customer_profiles_challenge and customer_transactions_challenge CSVs in this folder or data/. Run all cells. Raw customer data is not published.

## Limitations
Single target month, small sample, ambiguous duplicate shipping fees and unverified point-in-time availability.

Author: Shujan Almutairi | Tuwaiq Academy
