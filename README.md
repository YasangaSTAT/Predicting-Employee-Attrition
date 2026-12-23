# Employee Attrition Prediction – Kaggle Playground Series S6E12

## Project Overview

This project focuses on predicting employee attrition using machine learning techniques. The objective is to develop a classification model that estimates the probability of an employee leaving an organization based on various employee-related features.

The project was developed as part of the **Kaggle Playground Series – Season 6, Episode 12**, where model performance is evaluated using the Area Under the Receiver Operating Characteristic Curve (ROC-AUC).

## Dataset

The dataset contains employee-related information, including demographic, professional, and organizational features.

- **Training observations:** 699,689
- **Testing observations:** 299,867
- **Target variable:** `attrition`
- **Prediction type:** Binary classification
- **Evaluation metric:** ROC-AUC

## Methodology

The project follows a structured machine learning workflow:

1. **Data Exploration and Preprocessing**
   - Examining data structure, distributions, and missing values.
   - Identifying numerical and categorical variables.
   - Preparing training and testing datasets.

2. **Feature Engineering**
   - Creating frequency-based features.
   - Extracting meaningful information from decimal and numerical values.
   - Developing additional features to capture hidden patterns in the data.

3. **Model Development**
   - Implementing LightGBM and XGBoost classification models.
   - Applying hyperparameter configurations to improve predictive performance.
   - Using early stopping to control unnecessary training.

4. **Model Validation**
   - Applying Stratified 5-Fold Cross-Validation.
   - Generating Out-of-Fold (OOF) predictions.
   - Evaluating models using ROC-AUC.

5. **Model Blending**
   - Combining LightGBM and XGBoost predictions.
   - Experimenting with probability-based and logit-based blending.
   - Comparing individual model performance against the blended model.

## Models and Results

The following results were obtained during model development:

| Model | Overall OOF ROC-AUC |
|---|---:|
| LightGBM | 0.835646 |
| XGBoost | 0.836265 |
| LightGBM + XGBoost Blend | **0.836289** |

**Best Kaggle Public Leaderboard Score: 0.83758**

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- LightGBM
- XGBoost
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis (EDA).
- Feature engineering for structured datasets.
- Gradient boosting algorithms.
- Cross-validation and OOF prediction techniques.
- Hyperparameter tuning and early stopping.
- Ensemble learning and model blending.
- Evaluating classification models using ROC-AUC.
- Preparing Kaggle competition submissions.

## Project Objective

The main objective is to develop a reliable and accurate employee attrition prediction model by exploring different machine learning approaches, improving feature representation, and combining complementary models.

**This project demonstrates a practical application of statistical learning and machine learning techniques to a real-world human resources prediction problem.**
