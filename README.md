# Banking Transactions Analysis

Exploratory analysis in Python of a 1,000-row banking transactions dataset from Kaggle: which transaction characteristics relate to failed transactions and to fraud.

## Key findings
- Transfers are the most common transaction type (37.4%)
- No factor (type, device, amount, latency, bandwidth) was linked to failed transactions
- Mobile transactions had a higher fraud rate than desktop (51.2% vs 44.7%, p = 0.04), a borderline result that needs a larger dataset to confirm
- Fraud and failure rates (48% and 51%) are far above realistic levels and all data falls within one hour, so the results are exploratory

## What the notebook covers
Data cleaning, group comparisons, chi-square tests, t-tests, ANOVA, Pearson correlations, Cramér's V and an executive summary.

## How to run
1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/ziya07/transaction-data-for-banking-operations/data) and save it as `data/transaction_data.csv`
2. `pip install -r requirements.txt`
3. Open the notebook in Jupyter (an internet connection is needed once, to load the world map used for the Country column)

## Tools
Python, pandas, NumPy, SciPy, seaborn, matplotlib, GeoPandas
