# Water-Potability-Classification
Water potability classification using five machine learning models.
Authors: Mia Than and Alaya McCall
Course: CSC/DSCI 4850 Machine Learning

# Project Overview
This project compares five supervised machine learning models to predict whether water is potable (1) or non-potable (0) using nine physicochemical features.
# Dataset
The Water Potability dataset contains 3,276 samples. 
The file `water_potability.csv` is included in this repository.

# Repository structure
- Project.ipynb
- water_potability.csv: dataset
- `README.md`: this file

# Methodology
- Exploratory data analysis: missing values, duplicates, distributions, outliers, correlations, and class balance.
- Stratified 80/20 training/test split with random_state=42.
- Median imputation fitted on training data only; standardization for Logistic Regression, KNN, and SVM.
- Models: Logistic Regression (max_iter=1000), Decision Tree (max_depth=5), KNN (k=5), Random Forest (100 trees), and SVM (RBF kernel).
- A separate validation subset (20% of the training set) is used for Logistic Regression and Decision Tree loss plots.

# How to Run
1. Download or clone this repository. Remember to leep Final Project.ipynb and water_potability.csv in the same folder.
2. Install Python 3.10 and the required packages:
3. Open a terminal in the project folder and launch Jupyter Notebook:
4. Open Final Project.ipynb, select a Python 3 kernel, and use Run All to execute the notebook from top to bottom.

# Results
- Exploratory Data Analysis (EDA)
- Model Evaluation and Visualization
- Model Performance Comparison
Model	Accuracy	Precision	Recall	F1-score
Logistic Regression	0.610	0.000	0.000	0.000
Decision Tree	0.646	0.643	0.211	0.318
KNN	0.614	0.509	0.320	0.393
Random Forest	0.663	0.645	0.305	0.414
SVM	0.671	0.704	0.270	0.390
