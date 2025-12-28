# Diabetes Risk Prediction Using Health Indicators

## Overview
This project applies data science and machine learning techniques to predict diabetes status  (No Diabetes, Pre-Diabetes, Diabetes) using health indicators from the BRFSS dataset.

The goal is to build interpretable, well-evaluated models suitable for public health insights  and clinical risk screening support.

## Dataset
- Source: Behavioral Risk Factor Surveillance System (BRFSS)
- Target variable: Diabetes status (3 classes)
- Features include: BMI, age, blood pressure, cholesterol, lifestyle, and health indicators

## Approach
1. Data cleaning and preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature encoding and scaling
4. Model selection using cross-validation
5. Final model evaluation
6. Feature importance analysis

## Models Evaluated
- Logistic Regression
- Random Forest
- Gradient Boosting (Best Performing Model)

Models were compared using macro F1-score to handle class imbalance.

## Key Results
- Best cross-validated macro F1-score ≈ 0.40
- Model performance reflects real-world class imbalance and overlapping health indicators
- Important predictors include BMI, age, and general health indicators

## Insights
- Diabetes risk is influenced by multiple interacting health factors
- No single feature fully determines outcome
- Model highlights population-level trends rather than individual diagnosis

## Repository Structure
- data/
- figures/
- notebook/
- report/
- README.md
- requirements.txt

## Reproducibility
This project was developed using Python and Jupyter notebooks.

To reproduce the analysis:
1. Clone the repository
2. Install dependencies from requirements.txt
3. Run notebooks in sequential order inside the notebooks/ directory

## Author
Emmanuel Olusolade 

GitHub: https://github.com/eo-datascience