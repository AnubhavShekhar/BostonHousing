# Boston Housing Price Prediction

This project analyzes the Boston Housing dataset using various regression techniques in a Jupyter Notebook. The workflow includes exploratory data analysis (EDA), feature engineering, data transformation, and the application of Linear, Ridge, and Lasso regression models.

## Dataset

- **Source:** [OpenML Boston Housing Dataset (ID: 43465)](https://www.openml.org/d/43465)
- **Features:** 13 numerical/categorical features describing housing in Boston suburbs
- **Target:** Median value of owner-occupied homes (MEDV)

## Workflow Overview

1. **Import Libraries:**
   - numpy, pandas, matplotlib, scikit-learn
2. **Data Loading:**
   - Fetches the Boston Housing dataset from OpenML
3. **Exploratory Data Analysis (EDA):**
   - Data inspection, summary statistics, missing values, feature distributions
   - Correlation analysis and visualization
4. **Feature Engineering:**
   - Transformation of skewed features (log/square)
   - Removal of highly correlated features
   - Standardization of numeric features
5. **Modeling:**
   - Data split into train/test sets
   - Linear Regression
   - Ridge Regression
   - Lasso Regression
6. **Evaluation:**
   - $R^2$, Adjusted $R^2$, and RMSE metrics
   - Comparison of model performance

## How to Run

1. Clone or download this repository.
2. Ensure you have Python 3.7+ and the following packages installed:
   - numpy
   - pandas
   - matplotlib
   - scikit-learn
   - jupyter (for running the notebook)
3. Open `Boston_Housing.ipynb` in Jupyter Notebook or VS Code.
4. Run the notebook cells sequentially.

## Output

- The `images/` directory contains generated plots for EDA and feature transformations.
- The notebook displays model evaluation metrics and comparison tables.

## Notes

- The notebook is self-contained and fetches the dataset automatically.
- All figures are saved in the `images/` folder.
- The workflow can be adapted for other regression datasets with similar structure.
