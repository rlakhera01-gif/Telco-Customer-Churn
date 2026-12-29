# Telecom customer churn

A retention team has to decide how many customers to contact.

At the default 0.50 cutoff, the logistic regression model flagged **330** of 1,407 test customers. A cutoff selected using training folds flagged **556**, raising recall from **57.2% to 75.9%** while reducing precision.

[Notebook](notebooks/Telco%20Customer%20Churn.ipynb) · [IBM Telco dataset](data/Telco-Customer-Churn.csv)

## Results

| Cutoff | Customers flagged | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| 0.50 default | 330 | 0.648 | 0.572 | 0.608 |
| 0.30 selected on training data | 556 | 0.511 | 0.759 | 0.611 |

The model achieved **0.836 ROC AUC** and **0.623 average precision** on a test set with 374 churners.

Lowering the threshold adds **226 contacts**. Whether that is worthwhile depends on the cost and effectiveness of outreach, which this dataset does not measure.

## How the comparison works

1. Read 7,043 customer records, remove the identifier and convert total charges to numbers. Exclude 11 rows with missing charges.

2. Split the remaining 7,032 records into 5,625 training and 1,407 test rows, stratifying on churn.

3. Fit preprocessing and logistic regression in each of five training folds. Standardize numeric inputs and one-hot encode categories.

4. Select the cutoff that maximizes F1 on out-of-fold training probabilities. Refit on the training set, then evaluate both cutoffs on the same test customers.

The split is reused from the earlier analysis. A fresh cohort would help validate the outreach rule before a campaign.

## Run

Use Python 3.12 in a virtual environment from the repository root.

```bash
python -m pip install -r requirements.txt
jupyter notebook "notebooks/Telco Customer Churn.ipynb"
```

Run the cells from top to bottom to reproduce the threshold search, test metrics and confusion matrices.
