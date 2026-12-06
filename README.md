# California Housing Price Prediction Using Machine Learning

## 1. Project Overview
This project predicts median house values in California using Machine Learning regression algorithms.

The project uses the California Housing dataset available in Scikit-learn.

## 2. Problem Statement
Predict median house values of California block groups using features such as median income, house age, average rooms, population and geographical location.

## 3. Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## 4. Dataset Information
- Dataset: California Housing
- Total records: 20,640
- Input features: 8
- Target variable: Price
- Missing values: 0
- Duplicate records: 0

## 5. Machine Learning Models
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## 6. Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 0.5332 | 0.7456 | 0.5758 |
| Decision Tree | 0.4547 | 0.7037 | 0.6221 |
| Random Forest | 0.3275 | 0.5053 | 0.8051 |
| Tuned Random Forest | 0.3268 | 0.5040 | 0.8062 |

## 7. Best Model
The tuned Random Forest Regressor achieved the best test performance.

- MAE: 0.3268
- RMSE: 0.5040
- R² Score: 0.8062
- Training R²: 0.9742
- Testing R²: 0.8062

## 8. Feature Importance
The most influential feature was Median Income (MedInc), with an importance score of approximately 52.59%.

Other important features include:
- AveOccup
- Latitude
- Longitude
- HouseAge

## 9. Project Workflow
1. Data loading
2. Exploratory Data Analysis
3. Data inspection
4. Data visualization
5. Train-test splitting
6. Model training
7. Model comparison
8. Hyperparameter tuning using GridSearchCV
9. Model evaluation
10. Feature importance analysis
11. Residual analysis
12. Prediction testing

## 10. Model Saving
The trained model was saved using Joblib.

The original model file was approximately 276 MB and remained 62.41 MB after compression. Therefore, the model file is not included in this repository.

The Jupyter notebook contains the code required to train, tune, evaluate and reproduce the model.

## 11. Limitations
- The dataset contains block-group-level median house values, not individual house prices.
- Target values are capped at approximately $500,000.
- The model shows some overfitting.
- Predictions should not be treated as actual real-estate valuations.

## 12. Conclusion
The tuned Random Forest model achieved an R² score of approximately 80.62% on the test dataset.

This project demonstrates an end-to-end Machine Learning regression workflow, including data analysis, model training, hyperparameter tuning and evaluation.
