# Salary Prediction from Years of Experience

A small regression project that predicts salary from years of experience using simple linear regression.

## Dataset

The notebook loads `Salary_Data.csv`, with two columns — `YearsExperience` and `Salary` — and 30 rows (experience ranging from about 1 to 11 years in the data shown).

> **TODO (Mohd):** The CSV is not in this repository (the notebook reads it from a Google Colab path, `/content/Salary_Data.csv`), and the salary currency/unit is not stated. Add the data file (or link its source) and note the currency.

## Approach

- Plotted salary against years of experience to check the relationship
- Split the data into training and test sets (70/30)
- Fitted a scikit-learn `LinearRegression` model on the training set
- Plotted the fitted line against both the training and test data
- Used the model to predict a salary for a user-entered number of years of experience (for 6 years, the notebook's example prediction is about 82,939)

## Results (as reported in the notebook)

The notebook prints an error value of 3,737.42 on the test set. Note that the formula used computes the mean absolute error, even though the notebook labels it "MSE" — the label should be corrected to MAE.

## Tools

Python, pandas, NumPy, Matplotlib, scikit-learn, Jupyter Notebook (Google Colab)

## How to run

1. Add `Salary_Data.csv` to the project (see TODO above) and update the file path in the notebook.
2. Install the libraries: `pip install pandas numpy matplotlib scikit-learn`
3. Open `salary.ipynb` in Jupyter or Google Colab and run the cells in order. The final cell asks you to type a number of years of experience.

## What this project demonstrates

- The basic supervised-learning workflow: explore, split, fit, evaluate, predict
- Visualising a regression fit against training and test data
