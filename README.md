[README.md.txt](https://github.com/user-attachments/files/26325507/README.md.txt)
# Boston Housing Price Prediction using XGBoost

## Problem Statement
The goal of this project is to predict **median house prices** in Boston based on various housing features. Accurate predictions can help buyers, real estate agents, and analysts make informed decisions.

## Dataset
- **Source:** Boston Housing Dataset via `sklearn.datasets` / OpenML
- **Samples:** 506  
- **Features:** 13 input variables including:
  - `CRIM` – crime rate by town
  - `ZN` – proportion of residential land zoned for lots >25,000 sq.ft.
  - `INDUS` – proportion of non-retail business acres
  - `CHAS` – Charles River dummy variable (1 if tract bounds river; 0 otherwise)
  - `NOX` – nitric oxides concentration
  - `RM` – average number of rooms
  - `AGE` – proportion of owner-occupied units built prior to 1940
  - `DIS` – weighted distance to employment centers
  - `RAD` – index of accessibility to highways
  - `TAX` – property tax rate
  - `PTRATIO` – pupil-teacher ratio
  - `B` – proportion of Black population
  - `LSTAT` – lower status population percentage
- **Target:** `price` – median house value

## Exploratory Data Analysis (EDA)
- Checked **for missing values**: dataset is complete  
- Examined **statistical summary** (mean, min, max, std)  
- Calculated **correlation matrix** to understand feature relationships  
- Created a **heatmap** to visualize correlations  
  - Strong positive correlation: `RM` → `price`  
  - Strong negative correlation: `LSTAT` → `price`

## Data Preprocessing
- Split data into **features (`X`)** and **target (`Y`)**  
- Train/test split: 80% training, 20% testing (`random_state=2`)  
- Converted categorical columns (`CHAS`, `RAD`) to **integer type** for compatibility with XGBoost

## Model Training
- **Model:** `XGBRegressor` from XGBoost library  
- Trained on `X_train` and `Y_train`  
- Chosen for its ability to **capture non-linear patterns** and reduce overfitting

## Model Evaluation

**Training set:**
- R²: 0.999998  
- Mean Absolute Error (MAE): 0.0091  

**Testing set:**
- R²: 0.905  
- MAE: 2.07  

**Insights:**
- Model fits **training data extremely well**  
- Generalizes well to **unseen test data**  
- Scatter plot of actual vs predicted prices confirms **high accuracy**

## Conclusion
The XGBoost model successfully predicts Boston house prices with high accuracy. Features like **RM** and **LSTAT** are the most impactful. This project demonstrates the **end-to-end ML workflow** from EDA, preprocessing, modeling, to evaluation.
