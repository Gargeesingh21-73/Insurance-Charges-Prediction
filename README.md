# Insurance Charges Prediction using Multiple Linear Regression

Author: Gargee Singh

Registration Number: 23BCE11449

Application Number: IN26011964

Batch Number: 1A
Email ID:gargee.23bce11449@vitbhopal.ac.in

## Objective

The primary objective of this project is to build a **Multiple Linear Regression** model to estimate individual medical insurance charges based on personal and health-related factors. The model analyzes demographic and health information to predict medical insurance costs and identify the major factors affecting insurance charges.

---

## Dataset Link

- **Source:** https://www.kaggle.com/datasets/mirichoi0218/insurance
- **Target Variable:** `charges` (continuous numerical value representing medical insurance cost)

### Features

- **Numerical:**
  - `age`
  - `bmi`
  - `children`

- **Categorical:**
  - `sex`
  - `smoker`
  - `region`

---

## Libraries Used

- **pandas** – Data loading and preprocessing
- **numpy** – Numerical computations
- **scikit-learn**
  - train_test_split
  - LinearRegression
  - Label Encoding / One-Hot Encoding
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - R² Score
- **matplotlib** – Data visualization
- **seaborn** – Visualization (optional)

---

## Methodology

### 1. Data Understanding

- Loaded the dataset using Pandas.
- Displayed the first five records.
- Identified numerical, categorical and target variables.

### 2. Data Preprocessing

- Checked for missing values.
- Encoded categorical features (`sex`, `smoker`, and `region`).
- Split the dataset into **80% training** and **20% testing** sets.

### 3. Model Development

Built a **Multiple Linear Regression** model using the following features:

- Age
- Sex
- BMI
- Children
- Smoker
- Region

Target variable:

- Charges

The model was trained on the training dataset and predictions were generated for the testing dataset.

### 4. Model Evaluation

The model was evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

An **Actual vs Predicted Charges Scatter Plot** was also created to visualize the prediction performance.

---

## Results

| Metric | Value |
|---------|-------|
| Mean Absolute Error (MAE) | 4186.51 |
| Mean Squared Error (MSE) | 33635210.43 |
| R² Score | 0.7833 |

---

## Observations

- The model explains approximately **78%** of the variation in insurance charges.
- Smoking status has the strongest impact on insurance charges, followed by age and BMI.
- The scatter plot shows that most predictions are close to the actual values, although a few high-cost cases have larger prediction errors.

---

## Conclusion

This project successfully developed a Multiple Linear Regression model to predict medical insurance charges based on customer information. The results indicate that smoking status, age, and BMI are the most influential factors affecting insurance costs. The model achieved an R² score of approximately 0.78, indicating good predictive performance. However, Linear Regression assumes a linear relationship between features and the target variable, so it may not accurately capture complex non-linear patterns present in the data. More advanced models such as Random Forest or Gradient Boosting could further improve prediction accuracy.

---

## Repository Contents

- `Assignment-1.ipynb`
- `README.md`
