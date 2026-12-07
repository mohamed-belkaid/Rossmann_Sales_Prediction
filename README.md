
# Rossmann Store Sales Prediction

## 1. Project Overview

This project aims to predict daily sales for Rossmann drug stores using historical sales data and store-related information. It applies data analysis, data preprocessing, feature engineering, and machine learning techniques to identify sales patterns and develop predictive models.

## 2. Project Objectives

- Analyze historical sales data and identify important sales patterns.
- Explore the relationship between promotions, holidays, store characteristics, and sales.
- Perform data cleaning and feature engineering.
- Develop and compare different regression models.
- Evaluate model performance and generate sales predictions.

## 3. Dataset Description

The dataset comes from the [Rossmann Store Sales Competition](https://www.kaggle.com/competitions/rossmann-store-sales) on Kaggle.

It contains three files:

- `train.csv`: Historical sales data, including sales and customer information.
- `store.csv`: Store characteristics and information about promotions and competitors.
- `test.csv`: Store and calendar information used to generate sales predictions.

The training and testing datasets are merged with store information using the `Store` variable.

## 4. Exploratory Data Analysis

The exploratory analysis examines:

- Sales distribution and trends over time.
- Sales variations across days of the week and months.
- Differences in average sales by promotion and holiday status.
- Differences in sales across store types.
- The relationship between sales and customer numbers.
- Correlations between numerical variables.

## 5. Data Preprocessing and Feature Engineering

The preprocessing stage includes:

- Handling missing values.
- Checking duplicate and unusual observations.
- Converting variables to appropriate data types.
- Extracting date-related features, including year, month, day, and week.
- Creating additional features related to competition.
- Encoding categorical variables.
- Selecting relevant explanatory variables.

The `Customers` variable is excluded from model training because it is not available in the test dataset.

## 6. Machine Learning Models

Three regression algorithms are implemented:

1. **Linear Regression**
2. **Decision Tree Regressor**
3. **Random Forest Regressor**

The models are trained using historical data and evaluated using a chronological training-validation split.

## 7. Model Evaluation

Model performance is assessed using the following metrics:

- **Mean Absolute Error (MAE):** Measures the average absolute prediction error.
- **Root Mean Squared Error (RMSE):** Penalizes larger prediction errors.
- **R-squared (R²):** Measures the proportion of variance explained by the model.
- **Root Mean Squared Percentage Error (RMSPE):** Evaluates relative prediction errors, excluding observations with zero actual sales.

The models are compared to identify the best-performing approach.

## 8. Results

The three regression models were evaluated using a chronological validation dataset.

The Random Forest Regressor achieved the best overall performance:

| Metric | Random Forest |
|---|---:|
| MAE | 1,049.457 |
| RMSE | 1,619.673 |
| R² | 0.824 |
| RMSPE | 29.453% |

The results also include:

- Performance comparison of the three regression models.
- Actual versus predicted sales visualization.
- Feature importance analysis.
- Final sales predictions for the test dataset.

Random Forest was selected based on its overall validation performance.

## 9. Technologies and Libraries

**Programming Language:**
- Python

**Data Analysis and Visualization:**
- Pandas
- NumPy
- Matplotlib
- Seaborn

**Machine Learning:**
- Scikit-learn

**Development Environment:**
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## 10. Project Structure

```text
Rossmann_Sales_Prediction/
│
├── Rossmann_Sales_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

The original datasets and generated submission file are excluded from the GitHub repository.

## 11. Installation and Usage

### Clone the repository

```bash
git clone https://github.com/mohamed-belkaid/Rossmann_Sales_Prediction.git
```

### Navigate to the project directory

```bash
cd Rossmann_Sales_Prediction
```

### Install the required libraries

```bash
pip install -r requirements.txt
```

### Download the dataset

Download the competition data from the [Rossmann Store Sales Competition](https://www.kaggle.com/competitions/rossmann-store-sales/data).

Place the downloaded CSV files inside the `data/` directory.

### Run the notebook

Open `Rossmann_Sales_Prediction.ipynb` using Jupyter Notebook or Visual Studio Code and execute the cells.

## 12. Author

**Mohamed Belkaid**

Master's Student in Economic Analysis and Modeling

Interested in Econometrics, Economic Analysis, and Data Analytics.

[GitHub](https://github.com/mohamed-belkaid) | [LinkedIn](https://www.linkedin.com/in/mohamed-belkaid/)
