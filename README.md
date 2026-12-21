# Customer Churn Analysis & Prediction

Analysis of Telco customer data to find who is likely to leave, using Python and Power BI.

## Dataset
Telco Customer Churn (Kaggle, BlastChar): 7,043 rows, 21 columns. 11 rows with blank TotalCharges were removed.

## Key Findings
- Churn rate: 26.58%
- Monthly revenue lost: about $139K
- Month-to-month contracts churn the most
- Electronic check and Fiber optic customers churn more
- Customers in their first 12 months are at highest risk

## Model Results (test set)
| Model | Accuracy | Recall (churn) | ROC-AUC |
|---|---|---|---|
| Logistic Regression | 0.73 | 0.80 | 0.835 |
| Random Forest | 0.77 | 0.65 | 0.821 |

Logistic Regression was better at catching churners. Random Forest was used for the dashboard risk scores.

## Tools
Python (pandas, seaborn, scikit-learn), Power BI

## Dashboard
![Churn Dashboard](Dashboard.png)
