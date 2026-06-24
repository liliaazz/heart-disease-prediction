# Heart Disease Prediction Using Machine Learning

A machine learning project that predicts the presence of heart disease using clinical patient data from the UCI Heart Disease Dataset. Multiple models were trained and compared, including KNN, XGBoost, and Neural Networks.


## Project Overview

Heart disease remains one of the leading causes of death worldwide. Early prediction can help healthcare professionals identify at-risk patients and take preventive measures.

In this project, I built and compared multiple machine learning models to predict whether a patient has heart disease based on medical attributes such as age, cholesterol level, chest pain type, maximum heart rate, and other clinical indicators.

The project covers the complete machine learning workflow, including data cleaning, preprocessing, handling missing values, exploratory data analysis, model training, and performance evaluation.

## Dataset

The dataset used in this project is the UCI Heart Disease Dataset.

Dataset source:
https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data

The dataset contains patient medical records collected from multiple hospitals and includes demographic information, clinical measurements, and diagnostic results.

Target variable:

- 0 → No Heart Disease
- 1 → Heart Disease

## Data Preprocessing

Several preprocessing steps were performed before training the models:

- Removed the patient ID column because it does not provide predictive information.
- Removed the hospital column because it represents the source hospital rather than a medical characteristic.
- Converted the target variable into a binary classification problem:
  - 0 = No Heart Disease
  - 1 = Heart Disease
- Identified missing values across multiple features.
- Created missing-value indicator columns to preserve information about originally missing observations.
- Applied KNN Imputation to estimate missing numerical values.
- Scaled numerical features when required for distance-based and neural network models.

## Handling Missing Values

The dataset contained missing values 
To preserve as much information as possible, KNN Imputation was used to estimate missing values based on the similarity between observations rather than removing records or using simple mean imputation.

## Models Implemented

Three different machine learning approaches were trained and evaluated.

### 1. K-Nearest Neighbors (KNN)

KNN was used as a baseline model. It classifies patients based on similarity to nearby observations in the feature space.

### 2. XGBoost

XGBoost is a gradient boosting algorithm known for its strong performance on structured tabular datasets. It was used to capture complex feature interactions.

### 3. Neural Network

A feed-forward neural network was implemented to learn non-linear relationships between patient characteristics and heart disease outcomes.


## Feature Importance

Feature importance analysis was performed using XGBoost to identify which variables contributed most to the prediction.

Some of the most influential features included:

- Chest Pain Type
- Maximum Heart Rate
- ST Depression (oldpeak)
- Age
- Cholesterol Level




## Key Learnings

Through this project I gained practical experience in:

- Data cleaning and preprocessing
- Handling missing values with KNN Imputation
- Feature engineering
- Training machine learning models
- Building neural networks for classification
- Comparing different modeling approaches
- Evaluating model performance using multiple metrics
- Working with healthcare datasets


## Model Performance XGBOOST 

![XGBOOST RESULTS](image-1.png)
![analysis RESULTS](analysis.png)


ROC-AUC: 0.9103299856527977

## Model Performance when KNN & neural network

[0.33845454454421997, 0.8695651888847351]

## Model Performance Comparison

| Metric | Neural Network | XGBoost |
|----------|----------|----------|
| Accuracy | **86.96%** | 81.00% |
| Precision (Class 0) | N/A | 81% |
| Precision (Class 1) | N/A | 81% |
| Recall (Class 0) | N/A | 76% |
| Recall (Class 1) | N/A | 85% |
| F1-Score (Class 0) | N/A | 78% |
| F1-Score (Class 1) | N/A | 83% |
| Test Samples | 184 | 184 |



