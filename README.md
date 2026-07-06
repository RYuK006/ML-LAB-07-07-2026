# ML-LAB-07-07-2026

# Today's Learning Summary

This notebook demonstrates several fundamental concepts and techniques in data analysis and machine learning using Python libraries.

## 1. NumPy for Numerical Operations
-   **Array Creation:** Defined arrays for student scores.
-   **Basic Operations:** Calculated mean scores (`np.mean`), found the maximum score (`np.max`), and identified the index of the top scorer (`np.argmax`).

## 2. Pandas for Data Handling
-   **Data Loading:** Loaded data from `Students.csv` and `Iris.csv` into Pandas DataFrames (`pd.read_csv`).
-   **Data Inspection:** Displayed the head (`df.head()`), shape (`df.shape`), and descriptive statistics (`df.describe()`) of DataFrames.
-   **Data Filtering:** Used `isin()` to filter rows based on specific grade criteria (e.g., 'A', 'A+').

## 3. Matplotlib for Data Visualization
-   **Bar Plots:** Created a bar chart to visualize student marks (`plt.bar`), including customizing title, labels, and grid.

## 4. Linear Regression Implementation
-   **Dataset:** Used the Iris dataset (specifically `SepalWidthCm` as feature and `SepalLengthCm` as target) to build linear regression models.
-   **Normal Equation:** Implemented linear regression using the analytical Normal Equation method to find coefficients.
-   **Gradient Descent:** Implemented linear regression using an iterative Gradient Descent algorithm to optimize coefficients.
-   **Model Evaluation:** Evaluated both models using key metrics:
    -   **Mean Squared Error (MSE):** Measured the average squared difference between actual and predicted values.
    -   **R-squared:** Quantified the proportion of variance in the dependent variable explained by the independent variable(s).
-   **Visualization:** Plotted the actual data points along with the fitted regression lines from both the Normal Equation and Gradient Descent models for visual comparison.
