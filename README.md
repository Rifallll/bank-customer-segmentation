# Bank Customer Segmentation and Classification

This repository contains the final project for the Machine Learning course. The project focuses on two main tasks: **Clustering** and **Classification** based on a bank transaction dataset.

## Project Overview

1. **Clustering (K-Means & PCA)**: 
   - Explored and preprocessed the transaction data (handling missing values, outliers, encoding categorical features, and standardizing numeric features).
   - Applied the **K-Means** algorithm to segment customers into 3 clusters based on transaction behaviors and account balances.
   - Used the **Elbow Method** to determine the optimal number of clusters and evaluated using the Silhouette Score.
   - Reduced dimensionality with **PCA** for 2D visualization of the clusters.
   - **Cluster Profiles**:
     - **Cluster 0 (Conservative)**: Lowest transaction activity and account balance.
     - **Cluster 1 (Young & Active)**: Youngest demographic with the highest transaction activity.
     - **Cluster 2 (Established)**: Oldest demographic with the highest average account balance.

2. **Classification (Decision Tree & Random Forest)**:
   - Used the clustered data (with the cluster labels as the `Target`) to train a classification model.
   - Built a baseline **Decision Tree Classifier**.
   - Built an alternative **Random Forest Classifier** to compare performance.
   - Applied **Hyperparameter Tuning** using `GridSearchCV` on the Random Forest model to optimize accuracy, precision, recall, and F1-score.

## Files Description

- `[Clustering]_Submission_Akhir_BMLP_Rifal_Azhar_Permana.ipynb`: Notebook containing the full EDA, preprocessing, and K-Means clustering pipeline.
- `[Klasifikasi]_Submission_Akhir_BMLP_Rifal_Azhar_Permana.ipynb`: Notebook containing the classification pipeline using Decision Tree and Random Forest.
- `*.h5`: Exported models using `joblib` (K-Means, PCA, Decision Tree, Random Forest).
- `*.csv`: Preprocessed dataset and the dataset with inverse-transformed values containing the cluster `Target`.

## Tools & Libraries Used

- Python
- pandas & numpy
- scikit-learn
- matplotlib & seaborn
- yellowbrick
