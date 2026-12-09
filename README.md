# House Price Prediction with Linear Regression

A machine learning project that applies **Linear Regression** to the **King County House Sales** dataset to estimate house prices and compare model performance across different validation methods.

The project was completed in **Weka 3.8.6** following the **CRISP-DM** workflow, from data preparation and exploratory analysis to model evaluation.

## Dataset

The dataset contains residential property sales from King County.

| Property | Value |
|---|---:|
| Records | 21,613 |
| Features | 19 |
| Missing values | 0 |
| Dataset | King County House Sales |

Before modeling:

- `id` and `date` were removed
- numerical features were normalized to the `[0,1]` range
- exploratory analysis was performed to examine relationships between variables

## Methodology

The workflow included:

1. Exploratory Data Analysis (EDA)
2. Data preprocessing
3. Feature selection
4. Normalization
5. Linear Regression modeling
6. 10-Fold Cross-Validation
7. 80/20 Train-Test Holdout
8. Model evaluation

The analysis showed a clear positive relationship between `sqft_living` and `price`: larger living areas generally corresponded to higher sale prices in the dataset.

## Model Results

Two validation strategies were used to evaluate the model.

| Metric | 10-Fold Cross-Validation | 80/20 Train-Test |
|---|---:|---:|
| Correlation Coefficient (R) | **0.8356** | **0.8317** |
| MAE | **0.0165** | **0.0169** |
| RMSE | **0.0264** | **0.0282** |

The results were similar across both evaluation methods.  
10-Fold Cross-Validation produced a slightly higher correlation coefficient and lower MAE and RMSE values.

> **Note:** `0.8356` is the correlation coefficient between predicted and actual values. It is not an accuracy score.

## Tools and Concepts

- Weka 3.8.6
- Machine Learning
- Linear Regression
- CRISP-DM
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Feature Selection
- Normalization
- Cross-Validation
- Model Evaluation

## Project Report

📄 [View the Full Project Report](./HOUSE_PRICE_LINEAR_REGRESSION_FINAL_REPORT.pdf)

The report contains the theoretical background, methodology, exploratory analysis, visualizations, model configuration, and evaluation results.

## Implementation Note

The project was developed through the **Weka 3.8.6 graphical interface**, so there is no separate source-code implementation in this repository.

## Authors

- Mert Uğur
- Tolga Uslu
