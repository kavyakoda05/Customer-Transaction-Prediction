# Customer Transaction Prediction

## Project Overview

This project focuses on predicting whether a customer is likely to make a transaction in the future.

The project follows a complete machine learning workflow, including data understanding, exploratory data analysis, data preprocessing, class imbalance analysis, model building, model evaluation, hyperparameter tuning, and final model selection.

Multiple classification models were developed and compared using **Accuracy, Precision, Recall, F1 Score, and ROC-AUC**.

## Problem Statement

The objective of this project is to build a machine learning model that helps a bank identify which customers are likely to make a transaction in the future.

The dataset contains anonymized features, meaning the actual business meaning of the individual features is not provided. The target variable is binary:

* **0:** Customer is not expected to make a transaction.
* **1:** Customer is expected to make a transaction.

The project involves performing data analysis, preparing the data for machine learning, handling class imbalance, building multiple classification models, comparing their performance, and selecting the best-performing model.


## Dataset

The dataset belongs to the **banking domain** and contains anonymized customer transaction data.

### Dataset Download

The dataset is not included in this repository because of its large size (288 MB).

Download the dataset from:

https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1003-CustTransPred.zip

### Dataset Setup

After downloading the dataset:

1. Place the dataset inside the "data" folder.
2. Make sure the dataset file is named "train(1).csv".

The dataset path should be:

"data/train(1).csv"


**Dataset Structure:**

**Rows:** 200,000
**Columns:** 202
**Identifier column:** ID_code
**Target column:** target
**Feature columns:** var_0 to var_199
**Number of features:** 200
**Feature type:** Numerical (float64)
**Target type:** Binary (int64)

Since the features are anonymized, their individual business meanings
are not available.

Since the features are anonymized, their individual business meanings
are not available.

The dataset contains **200 anonymized numerical features**.
The features do not have specific business names or meanings.
The target variable is binary.
Target value **0** represents customers who are not expected to make a transaction.
Target value **1** represents customers who are expected to make a transaction.

Because the dataset is imbalanced, accuracy alone is not sufficient for evaluating model performance.



## Project Workflow
```text
Data Collection
      ↓
Data Understanding
      ↓
Exploratory Data Analysis
      ↓
Data Preprocessing
      ↓
Train-test-split
      ↓
Class Imbalance Analysis
      ↓
Model Building
      ↓
Model Evaluation
      ↓
Hyperparameter Tuning
      ↓
Final Model Selection
```


## Exploratory Data Analysis

The following analyses were performed:

* Dataset shape and structure analysis
* Data type inspection
* Statistical summary of numerical features
* Missing value analysis
* Duplicate value analysis
* Target class distribution analysis
* Identification of identifier and feature column
* Feature distribution analysis
* Correlation analysis
* Skewness analysis
* Outlier exploration using boxplots

### Key Insights

* The dataset contains 200 anonymized numerical features.
* The identifier column ID_code is excluded from model training.
* The target variable is imbalanced.
* The notebook reports no missing values and no duplicate records.
* Most sample feature distributions show considerable overlap between
  target classes.
* Individual features generally show weak correlation with the target.
* Several features show skewness and outliers.
* Since no single feature clearly separates the target classes combining multiple features through machine learning models is
appropriate.

* Because the target is imbalanced, accuracy alone can be misleading;
additional metrics such as Precision, Recall, F1 Score, and ROC-AUC
are also used.

## Data Preprocessing

The following preprocessing steps were performed:

* A copy of the original dataset was created for modeling.
* The identifier column ID_code was removed.
* Features and the target variable were separated.
* The data was split into training and testing sets using an 80:20
split.
* Stratified sampling was used to preserve the target class
distribution.
* Median imputation was included in the model pipelines.
* Standard scaling was applied to Logistic Regression.
* Machine learning pipelines were used to help prevent data leakage.


## Class Imbalance Handling

The target variable was imbalanced. To address this issue, class imbalance was considered during model development.

* **Logistic Regression:** SMOTE was applied within the training
pipeline.
* **Decision Tree:** class_weight="balanced" was used.
* **Random Forest:** class_weight="balanced" was used.
* **XGBoost:** scale_pos_weight was calculated from the ratio of
negative to positive samples in the training data.

Model performance was evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC


## Models Used

The following machine learning models were developed and evaluated:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* XGBoost Classifier

Hyperparameter tuning using **RandomizedSearchCV** was also performed for:

* Logistic Regression
* XGBoost


## Model Performance

| Model                     | Accuracy | Precision | Recall | F1 Score |    ROC-AUC |
| ------------------------- | -------: | --------: | -----: | -------: | ---------: |
| Tuned Logistic Regression |   0.7893 |    0.2903 | 0.7609 |   0.4206 | **0.8584** |
| Logistic Regression       |   0.7894 |    0.2907 | 0.7609 |   0.4207 | **0.8584** |
| Tuned XGBoost             |   0.8004 |    0.2926 | 0.6960 |   0.4120 |     0.8340 |
| XGBoost                   |   0.7836 |    0.2695 | 0.6744 |   0.3851 |     0.8149 |
| Random Forest             |   0.8996 |    1.0000 | 0.0012 |   0.0025 |     0.7363 |
| Decision Tree             |   0.7267 |    0.1746 | 0.4614 |   0.2533 |     0.6341 |


## Best Model

**Tuned Logistic Regression** was selected as the final model based on its overall performance.

The model achieved:

* **ROC-AUC:** 0.8584
* **Accuracy:** 0.7893
* **Recall:** 0.7606
* **F1 Score:** 0.4206

Although Random Forest achieved the highest accuracy, its recall and F1 Score were extremely low. This indicates that it failed to identify most positive-class observations.

Therefore, accuracy alone was not used for final model selection.

Tuned Logistic Regression achieved the highest ROC-AUC score and demonstrated strong recall performance, making it more suitable for this imbalanced binary classification problem.


## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* imbalanced-learn


## How to Run

1. Clone or download this repository.

2. Install the required libraries:

pip install -r requirements.txt

3. Place the dataset in the data/ folder.

4. Open customer_transaction_prediction.ipynb.

5. Update the dataset path in the data-loading cell if required.

6. Run the notebook cells sequentially.

## Project Structure
```text
Customer-Transaction-Prediction/
│
├── Customer_Transaction_Prediction.ipynb
├── README.md
├── requirements.txt
│
└── data/
```    └── dataset.csv



## Conclusion

Multiple machine learning models were developed and compared for customer transaction prediction.

The results demonstrated that relying only on accuracy can be misleading when working with an imbalanced dataset. For example, Random Forest achieved the highest accuracy but had extremely low recall, meaning that it failed to identify most customers in the positive class.

Based on ROC-AUC, recall, and overall classification performance, **Tuned Logistic Regression was selected as the final model**, achieving a **ROC-AUC score of 0.8584** ans a recall of 0.7609.

This project demonstrates a complete machine learning workflow, including exploratory data analysis, preprocessing, class imbalance handling,model building, model comparison, hyperparameter tuning, and final model selection.
 
