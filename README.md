# Customer Analytics: Segmentation & Churn Prediction

## Business Problem
A retail business wants to understand which customers are most valuable, which are at risk of leaving, and what's driving revenue — using only its own transaction history. This project simulates that analysis end-to-end: from raw transaction data to a concrete retention recommendation.

## Dataset
**Online Retail II** (UCI Machine Learning Repository) — ~1.07 million transaction line-items from a UK-based online gift retailer, covering December 2009 to December 2011.
Source: [https://www.kaggle.com/datasets/lakshmi25npathi/online-retail-dataset](https://www.kaggle.com/datasets/lakshmi25npathi/online-retail-dataset)

## Approach
1. Cleaned ~1.07M raw transaction records — removed cancelled orders, missing customer IDs, and invalid (negative/zero) quantities and prices
2. Loaded cleaned data into MySQL for exploratory SQL analysis (revenue by country, top products, monthly trends)
3. Performed EDA in Python (pandas, matplotlib, seaborn) — trend, seasonality, and order-value distribution analysis
4. Engineered RFM (Recency, Frequency, Monetary) scores for all 5,878 identified customers
5. Segmented customers two ways — rule-based quartile scoring and K-Means clustering — and directly compared the two approaches
6. Built a Logistic Regression model to predict customer churn, using a 180-day inactivity threshold

## Key Findings

- **Revenue concentration**: The top 10 customers alone account for **16.04%** of total revenue (£17,374,804 across all identified customers).
- **Rule-based segmentation**: 31% of customers ("Champions") drive **75.89%** of all revenue — the single strongest finding in the project.
- **Clustering validation**: K-Means (k=4, chosen via the elbow method) agreed with rule-based segments almost perfectly on "Lost" customers (99.9% overlap), but revealed that the rule-based "Regular" bucket — 41% of the entire customer base — actually contained three behaviorally distinct groups that simple threshold rules couldn't tell apart.
- **Churn prediction**: Using a 180-day inactivity threshold, 40.83% of customers are classified as churned. A Logistic Regression model (trained on Frequency, Monetary, AvgOrderValue, and Tenure) reached **81.38% accuracy** and **77.08% recall** on held-out data — well above the ~59% baseline of guessing the majority class.
- **Model interpretation**: Frequency was by far the strongest churn predictor. Tenure showed a counterintuitive positive coefficient, traced to its correlation with Recency for one-time early purchasers — a genuine, documented limitation rather than an overlooked bug.

## Limitations
- Single dataset with no external signals (support tickets, browsing behavior, competitor pricing) that would likely improve predictions
- 180-day churn threshold is a reasoned choice for a seasonal gift retailer, not a universal standard
- Tenure and Recency are correlated in this dataset, which limits how cleanly Tenure's effect on churn can be interpreted on its own

## Tools
Python (pandas, matplotlib, seaborn, scikit-learn, NumPy), MySQL, Google Colab

## How to Run
1. Download the dataset from the Kaggle link above
2. Open `notebook.ipynb` in Google Colab or Jupyter
3. Run all cells top to bottom
