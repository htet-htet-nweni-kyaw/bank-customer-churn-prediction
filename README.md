# Bank Customer Churn Prediction

A machine learning project focused on predicting bank customer churn through supervised classification, data preprocessing, class balancing, and predictive model evaluation.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Project Overview

Customer churn is an important challenge in the banking industry. Identifying customers who are likely to discontinue banking services can support customer retention strategies and data-driven business decisions.

This project develops and compares Logistic Regression and Random Forest classifiers to predict customer churn based on customer characteristics and banking-related information.

## Project Highlights

| Component | Details |
|---|---|
| Dataset Size | 10,000 records (reported) |
| Machine Learning Models | 2 |
| Best Performing Model | Random Forest |
| Best Test Accuracy | 84.00% |
| Best Test F1-Score | 60.10% |
| Best ROC-AUC | 84.65% |
| Class Balancing | SMOTE |
| Validation Method | Stratified 10-Fold Cross-Validation |
| Classification Type | Binary Classification |

## Project Objectives

- Explore customer churn patterns in banking data.
- Identify features associated with customer churn.
- Perform data cleaning and preprocessing.
- Address class imbalance using SMOTE.
- Develop and compare supervised machine learning models.
- Evaluate predictive performance using multiple classification metrics.
- Explore potential customer retention applications.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming and machine learning |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computation |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Classification and model evaluation |
| Imbalanced-learn | Class imbalance handling |
| Jupyter Notebook | Development and experimentation |

## Dataset

- **Dataset:** Bank Customer Churn Dataset
- **Author:** Gaurav Topre
- **Source:** Kaggle
- **Records:** 10,000
- **Features:** 11 input features and 1 target variable
- **Target Variable:** Churn (0 = Retained, 1 = Churned)

[Download Dataset from Kaggle](https://www.kaggle.com/datasets/gauravtopre/bank-customer-churn-dataset)

### Dataset Setup

Download the dataset from Kaggle and place the CSV file in the same directory as the Jupyter Notebook.

Ensure the filename is `Bank Customer Churn Prediction.csv`.

## Project Workflow

1. Dataset Collection
2. Dataset Background and Characteristics
3. Data Cleaning
4. Exploratory Data Analysis
5. Feature Encoding and Scaling
6. Train-Test Splitting
7. Class Imbalance Handling
8. Model Training
9. Cross-Validation
10. Model Evaluation and Comparison
11. Feature Importance Analysis

## Data Preprocessing

The preprocessing workflow includes:

- Missing value analysis
- Categorical feature encoding
- IQR-based outlier detection
- Feature scaling using StandardScaler
- Stratified train-test splitting
- SMOTE-based class balancing

These techniques prepare the dataset for supervised machine learning and address challenges associated with imbalanced classification.

## Machine Learning Models

### Logistic Regression

Logistic Regression serves as a baseline classification model for predicting customer churn probabilities.

It provides an interpretable approach to binary classification.

### Random Forest

Random Forest is an ensemble learning algorithm that combines multiple decision trees to capture complex relationships between customer characteristics and churn outcomes.

It also provides feature importance scores for exploring influential predictors.

## Model Performance

The following results were obtained from the latest notebook execution.

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 71.70% | 84.00% |
| Precision | 39.06% | 61.01% |
| Recall | 69.78% | 59.21% |
| F1-Score | 50.09% | 60.10% |
| ROC-AUC | 77.68% | 84.65% |

## Cross-Validation Results

| Model | Mean F1-Score | Standard Deviation |
|---|---:|---:|
| Logistic Regression | 48.92% | 2.21% |
| Random Forest | 60.92% | 3.01% |

Random Forest achieved a higher mean cross-validation F1-score than Logistic Regression.

These are reported validation results. The preprocessing and resampling procedures should be audited to confirm that information leakage is prevented within each validation fold.

## Best Performing Model

Random Forest achieved the highest accuracy, precision, F1-score, and ROC-AUC among the evaluated models.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 84.00% |
| Precision | 61.01% |
| Recall | 59.21% |
| F1-Score | 60.10% |
| ROC-AUC | 84.65% |

Although Random Forest achieved stronger overall performance, Logistic Regression demonstrated higher recall.

The preferred model may depend on the relative business costs of missing churn customers and incorrectly identifying retained customers as potential churners.

## Model Evaluation Techniques

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve
- Area Under the ROC Curve
- Stratified Cross-Validation

F1-score is particularly useful for comparing models on imbalanced datasets because it considers both precision and recall.

## Exploratory Data Analysis

The project explores customer characteristics, feature relationships, and class distribution to understand potential churn patterns.

Visualisation techniques include:

- Class distribution analysis
- Correlation heatmaps
- Class balancing comparisons
- Model performance comparisons
- ROC curve analysis
- Feature importance ranking
## Project Visualisations

### 1. Customer Churn Distribution

![Class Distribution](images/class_distribution.png)

### 2. Feature Correlation Analysis

![Correlation Heatmap](images/correlation_heatmap.png)

### 3. Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

### 4. Model Performance Comparison

![Model Comparison](images/model_comparison.png)

### 5. ROC Curve Analysis

![ROC Curves](images/roc_curves.png)

### 6. Random Forest Feature Importance

![Feature Importance](images/feature_importance.png)



## Key Findings

- Random Forest achieved 84.00% test accuracy.
- Random Forest achieved the highest F1-score of 60.10%.
- Logistic Regression achieved a higher recall of 69.78%.
- Random Forest demonstrated stronger ROC-AUC performance.
- Class imbalance highlights the importance of evaluating metrics beyond accuracy.
- Feature importance analysis supports model interpretation.

## Potential Business Applications

- Identifying customers who may be at risk of churn.
- Supporting customer retention campaigns.
- Prioritising customer engagement strategies.
- Exploring customer behaviour patterns.
- Supporting data-driven banking decisions.

These are potential applications rather than validated business outcomes.

## Repository Structure

```text
bank-customer-churn-prediction/
│
├── bank_customer_churn_prediction.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/htet-htet-nweni-kyaw/bank-customer-churn-prediction.git
```

### 2. Navigate to the repository

```bash
cd bank-customer-churn-prediction
```

### 3. Install dependencies

Python 3.12 is recommended.

```bash
pip install -r requirements.txt
```

### 4. Prepare the dataset

Obtain the original Bank Customer Churn Prediction dataset.

Place the CSV file alongside the notebook using the following filename:

```text
Bank Customer Churn Prediction.csv
```

Ensure the dataset filename matches the path in the notebook.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open bank_customer_churn_prediction.ipynb and run the cells sequentially.

## Project Limitations

- Imbalanced target class distribution.
- Limited dataset representativeness.
- Evaluation based on a single dataset.
- Moderate recall for the Random Forest model.
- Potential model bias across customer groups.
- No independent external validation.
- No real-world banking deployment or business impact evaluation.
- Dataset provenance and dependency versions require further verification.

## Future Improvements

- Evaluate additional models such as XGBoost and LightGBM.
- Perform hyperparameter optimisation.
- Use leakage-safe preprocessing and SMOTE pipelines during cross-validation.
- Optimise classification thresholds based on business costs.
- Apply SHAP for more detailed model explainability.
- Evaluate fairness across customer demographics.
- Validate the model using independent datasets.
- Develop an interactive customer churn dashboard.

## Ethical Considerations

This project is intended for academic and educational purposes.

Customer data should be handled with appropriate privacy and confidentiality safeguards.

Model predictions should support human decision-making rather than automatically determine customer eligibility, access to financial services, or other consequential decisions.

## Academic Information

- University: Albukhary International University
- Programme: Bachelor of Computer Science
- Course: CCS2213 Machine Learning

## Author

Htet Htet Nweni Kyaw

Computer Science Undergraduate

Interests: Machine Learning, Artificial Intelligence, and Data Analytics.

## Acknowledgements

Special thanks to the original dataset creators, Albukhary International University, and the open-source Python machine learning community.
