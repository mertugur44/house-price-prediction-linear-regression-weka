# House Price Prediction with Linear Regression

This project applies **Linear Regression** to the **King County House Sales** dataset to estimate residential property prices and evaluate model performance using different validation methods.

The analysis was conducted using **Weka 3.8.6** and follows the **CRISP-DM** methodology, covering data preparation, exploratory analysis, model development, and performance evaluation.

## Dataset

The dataset contains residential property sales and associated property characteristics from King County.

| Property | Value |
| --- | --- |
| Dataset | King County House Sales |
| Records | 21,613 |
| Attributes after preprocessing | 19, including the target variable |
| Missing values | 0 |

## Data Preprocessing

The following preprocessing steps were applied before model development:

- Removal of the `id` and `date` attributes
- Feature selection
- Normalization of numerical features to the `[0,1]` range
- Exploratory analysis of relationships between variables

The exploratory analysis identified a positive relationship between `sqft_living` and `price`, indicating that properties with larger living areas generally had higher sale prices.

## Methodology

The project follows a CRISP-DM-based machine learning workflow:

1. Exploratory Data Analysis (EDA)
2. Data preprocessing
3. Feature selection
4. Normalization
5. Linear Regression modeling
6. 10-Fold Cross-Validation
7. 80/20 Train-Test Holdout
8. Model performance evaluation

Data preprocessing, model configuration, and evaluation were performed through the Weka graphical interface.

## Model Results

Two validation strategies were used to evaluate the Linear Regression model.

| Metric | 10-Fold Cross-Validation | 80/20 Train-Test |
| --- | ---: | ---: |
| Correlation Coefficient (R) | **0.8356** | **0.8317** |
| Mean Absolute Error (MAE) | **0.0165** | **0.0169** |
| Root Mean Squared Error (RMSE) | **0.0264** | **0.0282** |

MAE and RMSE values are reported on the normalized `[0,1]` target scale rather than in actual currency units.

Both validation methods produced similar results. The 10-Fold Cross-Validation method achieved a higher correlation coefficient and lower MAE and RMSE values.

## Technologies and Methods

| Area | Tools / Methods |
| --- | --- |
| Machine Learning Platform | Weka 3.8.6 |
| Project Methodology | CRISP-DM |
| Prediction Model | Linear Regression |
| Data Analysis | Exploratory Data Analysis (EDA) |
| Data Preparation | Data Preprocessing, Feature Selection |
| Feature Scaling | Normalization |
| Validation | 10-Fold Cross-Validation, 80/20 Train-Test Holdout |
| Evaluation Metrics | Correlation Coefficient, MAE, RMSE |

## Project Report

The project report contains the theoretical background, dataset analysis, preprocessing steps, visualizations, model configuration, validation methods, and evaluation results.

[View the Full Project Report (PDF)](./HOUSE_PRICE_LINEAR_REGRESSION_FINAL_REPORT.pdf)

## Authors

- Mert Uğur
- Tolga Uslu
