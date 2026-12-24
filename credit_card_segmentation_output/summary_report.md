
# Credit Card Customer Segmentation - Summary Report

## 1. Business Problem and Dataset

The objective of this project was to group credit card customers according to their
financial activity and card usage behaviour. The bank can use these groups to
understand different customer types and plan relevant services or marketing offers.
The Kaggle Credit Card Dataset was used. It contains customer-level information
about balances, purchases, cash advances, credit limits, payments and card tenure.
After removing duplicate records, the dataset contains 8950 customer records.
The CUST_ID column was removed because it is only a unique identifier and does not
provide useful information about spending behaviour.

## 2. Data Cleaning and Feature Engineering

The dataset was inspected using shape, head and info. Missing values in
CREDIT_LIMIT and MINIMUM_PAYMENTS were filled with their respective median values.
Duplicate records were checked and removed. Histograms were created for BALANCE,
PURCHASES, CASH_ADVANCE, CREDIT_LIMIT and PAYMENTS. A TENURE boxplot and a
correlation heatmap were also used to understand the data. Customer-level analysis
included purchase utilisation, the top ten cash-advance customers, customers with
zero purchases and a Pareto analysis of purchase volume.

Four behavioural features were created: Monthly_Avg_Purchase,
Monthly_Avg_Cash_Advance, Limit_Usage and Payment_to_MinPayment_Ratio.
Outliers in selected monetary columns were capped using the IQR method with
three times the IQR. Log1p transformation was applied to skewed monetary features.
StandardScaler was then used to bring numerical features to a comparable scale.
This is important because distance-based clustering algorithms can be affected
by features with large numerical ranges.

## 3. Clustering Algorithms and Results

K-Means was tested for values of k from 2 to 10. The Elbow Method and Silhouette
Score were used to help select the number of clusters. The selected K was
3. Agglomerative Hierarchical Clustering was tested with Ward, Complete
and Average linkage. The selected linkage was average. A dendrogram was
used to inspect the hierarchical grouping and a four-cluster cut was used as the
starting choice. DBSCAN was tuned using the required eps and min_samples values.
The selected DBSCAN parameters were eps=0.5 and min_samples=10.
Noise points were reported separately because DBSCAN does not assign them to a
normal cluster.

## 4. Evaluation and Business Interpretation

The three algorithms were compared using Silhouette Score, Davies-Bouldin Index
and Calinski-Harabasz Index. Higher Silhouette and Calinski-Harabasz values are
generally preferred, while a lower Davies-Bouldin value is preferred. The
highest valid Silhouette Score in this run was produced by Agglomerative.
K-Means stability was also checked using five different random states, and the
mean and standard deviation of its Silhouette Scores were reported.

K-Means cluster profiles were created using average balance, purchases, cash
advance, credit limit, payments and tenure. Descriptive personas were assigned
from these averages. Premium-like groups may be considered for suitable premium
benefits, frequent purchasers for cashback or reward offers, cash-advance-reliant
groups for repayment guidance, and low-activity groups for reactivation campaigns.
These labels are business interpretations and should be checked with bank experts.

## 5. Next Steps

Future segmentation can be improved by adding customer income, credit score,
repayment history, delinquency information, occupation, product ownership and
channel preferences. The bank should validate the segments with business teams,
monitor campaign results and check fairness before using them for customer
decisions.
