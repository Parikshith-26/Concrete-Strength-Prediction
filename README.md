# Concrete Strength Prediction

## Project Overview

This project focuses on analysing concrete composition data and developing machine learning regression models to predict the compressive strength of concrete.

Concrete strength depends on several factors, including cement, blast furnace slag, fly ash, water, superplasticizer, aggregates and the age of the concrete mix.

The objective is to understand these factors through exploratory data analysis and build a machine learning model that can accurately estimate concrete compressive strength.

## Problem Statement

**Task 1:** Prepare a complete data analysis report on the concrete dataset.

**Task 2:** Create a machine learning model that predicts the future strength of a concrete mix based on its constituent composition and age.

## Dataset Description

**Dataset:** Concrete Compressive Strength Dataset

- Original observations: 1,030
- Features: 8 input variables
- Target variable: 1
- Total columns: 9
- Duplicate records removed: 25
- Final observations: 1,005

### Input Features

| Feature | Description |
|---|---|
| Cement | Cement quantity (kg/m³) |
| Slag | Blast furnace slag quantity (kg/m³) |
| Ash | Fly ash quantity (kg/m³) |
| Water | Water quantity (kg/m³) |
| Superplasticizer | Superplasticizer quantity (kg/m³) |
| Coarse Aggregate | Coarse aggregate quantity (kg/m³) |
| Fine Aggregate | Fine aggregate quantity (kg/m³) |
| Age | Concrete curing age (days) |

**Target Variable:** Concrete compressive strength (MPa).

## Project Workflow

### 1. Data Collection and Cleaning
- Loaded the dataset using Pandas.
- Checked dataset dimensions and data types.
- Identified missing values.
- Detected and removed 25 duplicate records.
- Examined unique values in each feature.

### 2. Exploratory Data Analysis (EDA)
- Descriptive statistical analysis.
- Univariate analysis using histograms.
- Outlier detection using boxplots.
- Skewness analysis.
- Bivariate analysis using scatter plots.
- Correlation analysis using a heatmap.

### 3. Data Preprocessing
- Separated input features and target variable.
- Split the dataset into 80% training and 20% testing data.
- Applied StandardScaler to numerical features.

### 4. Model Building
Implemented six regression algorithms:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Support Vector Regressor (SVR)
- K-Nearest Neighbors (KNN) Regressor

### 5. Model Evaluation

Evaluated the models using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Model Performance Comparison

| Model | MAE | MSE | RMSE | R² Score |
|---|---:|---:|---:|---:|
| Linear Regression | 8.8953 | 125.2456 | 11.1913 | 0.5802 |
| Decision Tree | 3.7555 | 34.9986 | 5.9160 | 0.8827 |
| Random Forest | **3.4999** | **27.6177** | **5.2553** | **0.9074** |
| Gradient Boosting | 4.1289 | 31.4036 | 5.6039 | 0.8947 |
| SVR | 8.3443 | 119.3095 | 10.9229 | 0.6001 |
| KNN | 7.1392 | 84.7520 | 9.2061 | 0.7159 |

## Best Performing Model

**Random Forest Regressor**

Random Forest achieved the best overall performance among the six regression algorithms.

| Evaluation Metric | Result |
|---|---:|
| MAE | 3.4999 |
| MSE | 27.6177 |
| RMSE | 5.2553 |
| R² Score | 0.9074 |

The model achieved an R² score of approximately **90.74%** on the test dataset, making it the best-performing model in this comparison.

## Sample Prediction

A sample concrete mix was provided to the trained Random Forest model.

| Feature | Value |
|---|---:|
| Cement | 300 |
| Slag | 100 |
| Ash | 0 |
| Water | 180 |
| Superplasticizer | 8 |
| Coarse Aggregate | 1000 |
| Fine Aggregate | 800 |
| Age | 28 days |

**Predicted Concrete Compressive Strength: 40.09 MPa**

## Key Findings

- Cement showed the strongest positive correlation with concrete strength (0.4883).
- Superplasticizer and age also showed positive correlations with strength.
- Water showed a negative correlation with concrete strength (-0.2696).
- Age had a highly positively skewed distribution.
- Random Forest outperformed the other five regression algorithms based on the evaluation metrics.

## Challenges Faced

| Challenge | Technique Used |
|---|---|
| Duplicate records | Removed duplicates using Pandas |
| Different feature scales | StandardScaler |
| Skewed distributions | Histograms and skewness analysis |
| Potential outliers | Boxplot and IQR-based analysis |
| Feature relationships | Scatter plots and correlation heatmap |
| Model performance comparison | MAE, MSE, RMSE and R² Score |

## Technologies Used

- **Programming Language:** Python
- **Environment:** Jupyter Notebook
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn

## Project Structure

```text
Concrete-Strength-Prediction/
│
├── Concrete_Strength_Prediction.ipynb
├── concrete.csv
└── README.md
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/Concrete-Strength-Prediction.git
```

2. Navigate to the project directory:

```bash
cd Concrete-Strength-Prediction
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Concrete_Strength_Prediction.ipynb` and run the cells.

## Conclusion

This project demonstrates the application of machine learning regression algorithms to predict concrete compressive strength using ingredient composition and curing age.

Six regression models were implemented and compared. Random Forest Regressor achieved the best performance, with an R² score of 0.9074 and an RMSE of 5.2553.

The trained model successfully predicted a compressive strength of approximately 40.09 MPa for a sample concrete mix.

The project highlights how exploratory data analysis and machine learning techniques can support the estimation of concrete strength based on its composition and curing age.
