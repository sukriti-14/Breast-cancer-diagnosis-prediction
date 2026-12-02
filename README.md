# Breast-cancer-diagnosis-prediction

## Overview

This project uses Machine Learning to predict whether a breast tumor is **Benign (B)** or **Malignant (M)** based on numerical features.

The project focuses on data exploration, preprocessing, visualization, and building a classification model using Logistic Regression.

## Problem Statement

Breast cancer diagnosis is a binary classification problem. The objective of this project is to develop a machine learning model that classifies tumor observations into two categories:

- **Benign (B):** Non-cancerous tumor.
- **Malignant (M):** Cancerous tumor.

## Dataset Information

The dataset contains 569 records and 30 numerical input features, along with one target column (`y`).

| Description | Value |
|---|---|
| Total Records | 569 |
| Input Features | 30 |
| Target Variable | y |
| Benign Samples | 357 |
| Malignant Samples | 212 |
| Missing Values | 0 |
| Duplicate Records | 0 |

The dataset also contains an `Unnamed: 0` column, which is removed during data cleaning.

**Target Labels:**
- B = Benign
- M = Malignant

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. Data Loading and Understanding
- Loaded the dataset using Pandas.
- Inspected dataset structure, columns, data types, and statistical summaries.
- Checked missing values and duplicate records.

### 2. Data Cleaning
- Removed the unnecessary `Unnamed: 0` column.
- Checked for missing values and duplicates.

### 3. Exploratory Data Analysis (EDA)
- Analyzed the distribution of target classes.
- Visualized numerical feature distributions using histograms.
- Used scatter plots to explore relationships between features.
- Created a correlation heatmap.
- Used box plots to examine feature distributions.

### 4. Data Preprocessing
- Separated input features and target variable.
- Split the data into training and testing sets (80:20).
- Used stratified splitting to preserve class proportions.
- Applied Label Encoding to the target variable.
- Applied RobustScaler to nine selected numerical features.
- Fitted the scaler on training data and transformed the test data using the same scaler.

### 5. Model Building

**Algorithm:** Logistic Regression

The model was trained using the preprocessed training dataset.

### 6. Model Evaluation

The model was evaluated on the test dataset using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Model Performance

| Evaluation Metric | Test Score |
|---|---:|
| Accuracy | 92.98% |
| Precision | 97.22% |
| Recall | 83.33% |
| F1-score | 89.74% |

These results represent the performance on the held-out test dataset.

## Project Structure

```text
Breast-Cancer-Diagnosis-Prediction/
│
├── data/
│   └── brca.csv
│
├── notebooks/
│   └── breast_cancer_diagnosis_prediction.ipynb
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Ensure the dataset is accessible.
4. Run the notebook cells sequentially to explore the data, preprocess it, train the model, and evaluate its performance.

**Note:** The current notebook loads the dataset using a raw GitHub URL embedded in its code.

## Conclusion

This project demonstrates the use of Exploratory Data Analysis, data preprocessing, feature scaling, and Logistic Regression for binary classification.

The model achieved 92.98% accuracy on the test dataset. The evaluation metrics also provide insight into its ability to identify both benign and malignant cases.

## Limitations

- This is an educational Machine Learning project.
- Model performance depends on the dataset and selected preprocessing steps.
- The model has not been validated for clinical use.
