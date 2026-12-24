
# Credit Card Customer Segmentation

## Project Overview
This project groups credit card customers based on financial and behavioural
features using K-Means, Agglomerative Hierarchical Clustering and DBSCAN.

## Dataset
Credit Card Dataset for Clustering (Kaggle):
https://www.kaggle.com/datasets/arjunbhasin2013/ccdata

Place CC_GENERAL.csv in the project folder before running the notebook.

## Requirements
Install libraries using:
pip install -r requirements.txt

## How to Run
1. Download the dataset.
2. Keep CC_GENERAL.csv and the notebook in the same folder.
3. Open the notebook in Jupyter.
4. Run all cells from top to bottom.

## Project Steps
1. Data loading and EDA
2. Feature engineering and preprocessing
3. K-Means clustering
4. Agglomerative hierarchical clustering
5. DBSCAN clustering
6. Algorithm comparison and business interpretation
7. Model saving and prediction

## Output Files
- cc_scaler.pkl
- cc_segmentation_model.pkl
- model_info.pkl
- summary_report.md
- requirements.txt

## Selected Results
- K-Means clusters: 3
- Agglomerative linkage: average
- DBSCAN eps: 0.5
- DBSCAN min_samples: 10
- Best Silhouette Score algorithm: Agglomerative
