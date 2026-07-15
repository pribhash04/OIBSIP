# Car Price Prediction with Machine Learning

## Objective

The objective of this project is to build and evaluate machine learning regression models that predict the selling price of a used car based on various features such as brand, manufacturing year, fuel type, transmission, kilometers driven, ownership history, and mileage.

## Dataset

**Dataset:** Car Details Dataset

### Features Used
- Car Name
- Brand (Extracted from Car Name)
- Year
- Car Age (Feature Engineered)
- Selling Price
- Present Price (if available)
- Kilometers Driven
- Fuel Type
- Seller Type
- Transmission
- Owner

### Target Variable
- Selling Price

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

- Data Loading
- Data Cleaning
  - Handling Missing Values
  - Removing Duplicate Records
  - Standardizing Categorical Values
- Feature Engineering
  - Calculating Car Age
  - Extracting Brand Name
- Exploratory Data Analysis (EDA)
  - Selling Price Distribution
  - Selling Price vs Fuel Type
  - Selling Price vs Car Age
- Encoding Categorical Variables
- Correlation Heatmap
- Train-Test Split
- Model Building
  - Linear Regression
  - Random Forest Regressor
- Model Evaluation
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - R² Score
- Feature Importance Analysis

## Machine Learning Models

- Linear Regression
- Random Forest Regressor

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

## Key Insights

- Car age has a negative impact on selling price, with older vehicles generally having lower resale values.
- Fuel type and transmission influence the selling price of used cars.
- Premium car brands tend to retain higher resale values.
- The Random Forest Regressor achieved better prediction performance than the baseline Linear Regression model.
- Feature importance analysis identified the most influential variables affecting car prices.

## Folder Structure

```
DataScience-Task3-CarPricePrediction/
│
├── car_details.csv
├── car_price_prediction.ipynb
└── README.md
```

## Author

**Pribhash Kashyap**