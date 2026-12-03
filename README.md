# Small Business Creditworthiness & Lending Risk Prediction

## Project Overview

This project focuses on predicting the creditworthiness of small businesses and identifying potential loan-default risks using Machine Learning algorithms.

Small businesses often face difficulties obtaining loans due to limited credit history and financial information. This project uses historical loan and business-related data to analyze risk patterns and help financial institutions make informed lending decisions.

## Objectives

- Analyze small-business loan and financial data.
- Identify factors that influence loan-default risk.
- Build machine learning classification models.
- Compare different algorithms based on performance.
- Improve model performance through hyperparameter tuning.
- Identify important features influencing loan-default predictions.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- SHAP

## Machine Learning Algorithms

1. **Logistic Regression** – Used as a baseline classification model.
2. **Random Forest** – Combines multiple decision trees to improve prediction performance.
3. **LightGBM** – Uses gradient boosting for efficient classification.
4. **XGBoost** – Uses optimized gradient boosting to improve predictions.

## Project Structure

```text
ML_Case_Study/
│
├── Data_Preprocessing.ipynb
├── EDA_FOIA_7a.ipynb
├── EDA_small_business_credit_risk.ipynb
├── model.ipynb
├── README.md
└── .gitignore
```

## Project Workflow

1. Data Collection
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Preparation
5. Model Building
6. Hyperparameter Tuning
7. Model Evaluation
8. Feature Importance and SHAP Explainability

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC
- Precision-Recall AUC

## Reported Model Results

According to the project presentation:

| Model | Accuracy | ROC-AUC | Default Recall |
|---|---:|---:|---:|
| Logistic Regression | 82.1% | 0.742 | 58.4% |
| Random Forest | 87.6% | 0.838 | 69.1% |
| Tuned LightGBM | 89.4% | 0.879 | 76.8% |

Tuned LightGBM achieved the best performance among the three models in the reported comparison.

## Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm shap jupyter
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/allunaidu2006/Square_Creditworthiness_Prediction.git
```

2. Open the project folder:

```bash
cd Square_Creditworthiness_Prediction
```

3. Install the required libraries.

4. Place the required dataset in the project folder. The original large datasets are not included in this repository because of GitHub file-size restrictions.

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Run the notebooks in the project workflow order.

## Dataset

The project uses small-business loan and financial information for credit risk analysis.

**Note:** Dataset files are excluded from GitHub due to their large size. Users must obtain the required dataset separately and place it in the appropriate project directory before running the notebooks.

## Expected Outcome

The project aims to develop a machine learning-based system that predicts potential loan defaults, identifies important risk factors, and supports financial institutions in making more informed lending decisions.

## Conclusion

This case study demonstrates the application of machine learning in small-business credit risk assessment. By comparing multiple classification algorithms, evaluating their performance, and explaining model predictions, the project aims to support better and more transparent lending decisions.

---

**Project:** Small Business Creditworthiness & Lending Risk Prediction

**Domain:** Machine Learning | Financial Risk Analysis

**Repository:** Square Creditworthiness Prediction
