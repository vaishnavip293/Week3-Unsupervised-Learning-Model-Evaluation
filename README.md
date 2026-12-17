# Week 3: Unsupervised Learning & Model Evaluation

## Project overview
This project demonstrates K-Means and Hierarchical Clustering, PCA, and evaluation of a Random Forest classification model using cross-validation and hyperparameter tuning.

## Dataset
`data/customer_behavior.csv` contains 360 synthetic customer records and five numerical behaviour features. A small number of values are intentionally missing to demonstrate median imputation. The dataset has no real customer information.

## How to run
1. Install Python 3.10 or later.
2. Install dependencies: `pip install -r requirements.txt`
3. Open the notebook: `jupyter notebook`
4. Run `notebooks/Week3_Unsupervised_Learning_Evaluation.ipynb` from the project root (if relative data path needs adjustment, use `data/customer_behavior.csv`).

## Methods
- Preprocessing: median imputation and standard scaling.
- Clustering: K-Means and Agglomerative (Hierarchical) Clustering.
- Cluster evaluation: Silhouette, Davies-Bouldin and Calinski-Harabasz scores.
- Dimensionality reduction: PCA to two components.
- Classification evaluation demonstration: Random Forest, 5-fold stratified cross-validation, GridSearchCV, confusion matrix, precision, recall, F1-score and ROC-AUC.

## Important note
The classification target is synthetically generated only to demonstrate evaluation methods. Results are educational examples and should not be interpreted as real-world business findings.
