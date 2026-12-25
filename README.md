# Telco Customer Churn Predictor
Predicts which telecom customers are likely to leave, so a company can try to keep them.

## Question
Can we predict which customers will churn?

## Data
IBM Telco Customer Churn sample dataset: 7,043 customers, 21 columns (11 rows with missing TotalCharges removed).
About 27% of customers churned.

## What I did
- Cleaned the data and explored churn patterns by contract, tenure, internet service and charges
- Encoded text columns and split the data with a stratified train/test split
- Compared a baseline, logistic regression (plain and balanced) and a random forest
- Checked results with 5-fold stratified cross-validation

## Results (5-fold cross-validation)
| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Baseline (always "stays") | 0.734 | 0.000 | 0.000 | 0.000 |
| Logistic Regression | 0.805 | 0.659 | 0.553 | 0.601 |
| Logistic Regression (balanced) | 0.747 | 0.516 | 0.799 | 0.627 |
| Random Forest | 0.794 | 0.647 | 0.496 | 0.561 |

Recommended model: balanced logistic regression. It catches about 80% of churners.
The price is more false alarms: about half of its warnings are wrong.
Accuracy alone is misleading here, because a baseline that always guesses "stays" scores 73% while finding no churners.

## Key findings
- Churn is highest among new customers, month-to-month contracts and fiber optic internet users.
- Monthly and total charges overlap with tenure, so their coefficients are less reliable.

## Limitations
One dataset from one company, no information on why customers left, results depend on the 50% decision threshold.

## How to run
Open the notebook in Google Colab and run all cells.
