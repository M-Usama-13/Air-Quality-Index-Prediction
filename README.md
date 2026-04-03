# Air Quality Prediction

Predicting Air Quality Index (AQI) using advanced machine learning techniques.

---

##Project Overview
This project leverages real-world air quality data to build and evaluate regression models for predicting AQI. The workflow includes data cleaning, visualization, feature engineering, model training (Linear Regression & Random Forest), hyperparameter tuning, and model evaluation.

##Features
- Data cleaning & preprocessing
- Exploratory data analysis (EDA) with visualizations
- Regression modeling: Linear Regression & Random Forest
- Hyperparameter tuning (GridSearchCV, RandomizedSearchCV)
- Model evaluation: MSE, RMSE, MAE, R²
- Model saving & loading (joblib)



## Model Details
- **Linear Regression:** Baseline model for AQI prediction.
- **Random Forest Regressor:** Advanced model with hyperparameter tuning for improved accuracy.
- **Evaluation Metrics:**
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
  - Mean Absolute Error (MAE)
  - R² Score
- **Model Saving:** Trained models are saved as `.pkl` files for reuse.

## Results
- The Random Forest model outperformed Linear Regression in all evaluation metrics.
- For detailed results and visualizations, see the notebook's conclusion section.
