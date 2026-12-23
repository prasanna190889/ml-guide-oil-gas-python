# Machine Learning in Python: Worked Notebooks

My worked notebooks from a self-study programme in machine learning, completed in 2026 alongside my PhD. I rebuilt each model from the book *Machine Learning Guide for Oil and Gas Using Python* by Hoss Belyadi and Alireza Haghighat (Elsevier, 2021). Along the way I added comments on what each step does and why.

I am building towards machine learning for energy systems, in particular planning and operating battery storage on distribution grids. These notebooks are the foundation of that work.

## Contents

| Folder | Topics |
|---|---|
| `notebooks/02_data_import_and_visualisation` | Importing data from CSV, Excel, HTML and SQL; Matplotlib and Seaborn plots; well-log and commodity-price plots; distribution, joint and pair plots |
| `notebooks/03_ml_workflows` | Feature scaling (standardisation, normalisation), principal component analysis (PCA), non-negative matrix factorisation (NMF) |
| `notebooks/04_unsupervised` | k-means, silhouette analysis, hierarchical clustering and dendrograms, DBSCAN, isolation forest for anomaly detection |
| `notebooks/05_supervised` | Multilinear and logistic regression, k-nearest neighbours, support vector machines, decision trees, gradient boosting, XGBoost, AdaBoost, missing-data imputation (KNN and iterative imputer), frac-intensity classification, rate-of-penetration prediction |
| `notebooks/06_neural_networks` | A Keras neural network to predict estimated ultimate recovery (EUR) in shale reservoirs |

## Data

The datasets are not included. They are the publisher's companion files for the book, so they are not mine to redistribute. To run a notebook, download the companion datasets from the publisher and update the file path in the first cell.

## Requirements

Python 3 with pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn, XGBoost, fancyimpute, missingno and Keras/TensorFlow.

## Credit

All methods and datasets come from Belyadi, H. and Haghighat, A. (2021), *Machine Learning Guide for Oil and Gas Using Python*, Gulf Professional Publishing (Elsevier). Any errors in these notebooks are mine.
