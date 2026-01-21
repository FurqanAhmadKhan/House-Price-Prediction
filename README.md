# House Price Prediction

## Description

This project aims to predict house prices based on various features of a property. The goal is to build a regression model that can accurately estimate the price of a house given its attributes like area, number of bedrooms, location, etc.

This repository contains a Jupyter Notebook (`HousePricePrediction.ipynb`) that walks through the process of data loading, preprocessing, model training, and evaluation.

## Dataset

The project uses the `HousePricePredictionDataset.csv` file. This dataset contains the following columns:

-   `Id`: A unique identifier for each record.
-   `Area`: The area of the house in square feet.
-   `Bedrooms`: The number of bedrooms.
-   `Bathrooms`: The number of bathrooms.
-   `Floors`: The number of floors.
-   `YearBuilt`: The year the house was built.
-   `Location`: The location of the house (e.g., Downtown, Suburban, Rural).
-   `Condition`: The condition of the house (e.g., Excellent, Good, Fair, Poor).
-   `Garage`: Whether the house has a garage (Yes/No).
-   `Price`: The price of the house (the target variable).

## Requirements

To run the notebook and reproduce the results, you will need Python and the following libraries:

-   `pandas`
-   `scikit-learn`

You can install these dependencies using pip:

```bash
pip install pandas scikit-learn
```

## Usage

1.  Clone this repository to your local machine.
2.  Make sure you have Jupyter Notebook or JupyterLab installed.
3.  Open the `HousePricePrediction.ipynb` file in Jupyter.
4.  Run the cells in the notebook sequentially to see the entire process from data loading to model evaluation.

## Methodology

The project follows these steps:

1.  **Data Loading:** The dataset is loaded from the CSV file into a pandas DataFrame.
2.  **Feature Selection:** A subset of relevant columns is selected for modeling: `Area`, `Bedrooms`, `Bathrooms`, `Floors`, `YearBuilt`, `Location`, `Condition`, `Garage`, and `Price`.
3.  **Data Preprocessing:**
    *   The categorical features (`Location`, `Condition`, `Garage`) are converted into a numerical format using one-hot encoding.
    *   The dataset is split into a training set (75%) and a testing set (25%).
4.  **Model Training:** Four different regression models are trained on the training data:
    *   Linear Regression
    *   Decision Tree Regressor
    *   Random Forest Regressor
    *   Gradient Boosting Regressor
5.  **Model Evaluation:** Each model's performance is evaluated on the testing set using the R-squared (R²) metric.

## Results

The R² scores for the different models are as follows:

-   **Linear Regression:** -0.0142
-   **Decision Tree:** -1.0714
-   **Random Forest:** -0.0935
-   **Gradient Boosting:** -0.0410

An R² score of 0 indicates that the model performs no better than the mean of the target variable. A negative R² score indicates that the model performs even worse. The results show that all the trained models have very poor predictive performance on this dataset.

## Future Work

The current models are not effective. Several steps could be taken to improve the predictions:

-   **Feature Engineering:** Create new features from the existing ones (e.g., house age).
-   **Hyperparameter Tuning:** Optimize the parameters for each model (e.g., using GridSearchCV or RandomizedSearchCV).
-   **Try Different Models:** Explore other regression algorithms like Support Vector Regression (SVR) or advanced ensemble methods like XGBoost and LightGBM.
-   **Data Cleaning:** Investigate the dataset for outliers or anomalies that might be affecting model performance.
-   **Analyze Feature Importance:** Understand which features are most influential in determining the price.
