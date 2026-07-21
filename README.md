# Insurance Charges Prediction using Multiple Linear Regression

**Author:** Gargee Singh

**Registration Number:** 23BCE11449

**Application Number:** IN26011964

**Batch Number:** 1A

---

## Objective

This project aims to build a **Multiple Linear Regression** model to predict medical insurance charges using customer information such as age, gender, BMI, number of children, smoking status, and residential region. The project also analyzes how these factors influence insurance costs and evaluates the performance of the regression model.

---

## Dataset Link

**Medical Cost Personal Dataset (Kaggle)**

https://www.kaggle.com/datasets/mirichoi0218/insurance

---

## Libraries Used

The following Python libraries were used to complete this project:

- **Pandas** – Data loading and preprocessing
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Scikit-learn**
  - Train-test data splitting
  - Multiple Linear Regression
  - Model evaluation using MAE, MSE and R² Score

---

## Methodology

### Data Exploration

- Imported the insurance dataset into Pandas.
- Examined the first few records and dataset structure.
- Identified numerical features, categorical features, and the target variable.

### Data Preparation

- Checked the dataset for missing values.
- Converted categorical columns (`sex`, `smoker`, and `region`) into numerical format using encoding.
- Divided the dataset into **80% training** data and **20% testing** data.

### Model Building

- Selected **age**, **sex**, **BMI**, **children**, **smoker**, and **region** as the independent variables.
- Used **charges** as the dependent variable.
- Trained a Multiple Linear Regression model using the training dataset.
- Generated predictions for the testing dataset.

### Performance Evaluation

The trained model was evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

An **Actual vs Predicted Charges** scatter plot was created to compare the model's predictions with the actual insurance charges.

---

## Results

- **Mean Absolute Error (MAE):** 4186.51
- **Mean Squared Error (MSE):** 33635210.43
- **R² Score:** 0.7833

### Key Findings

- The model explains nearly **78%** of the variation in insurance charges.
- Smoking status has the greatest influence on insurance costs.
- Age and BMI also contribute significantly to the prediction of medical expenses.

---

## Conclusion

The Multiple Linear Regression model successfully predicts insurance charges with good overall accuracy. The evaluation metrics indicate that the selected features provide useful information for estimating medical expenses. Smoking status, age, and BMI were identified as the most influential factors affecting insurance costs. Although the model performs well, it assumes a linear relationship between the input variables and the target variable. Because real-world healthcare costs can involve more complex interactions, advanced machine learning algorithms such as Random Forest or Gradient Boosting could be explored in future work to improve prediction accuracy.

---

## Repository Contents

- `Assignment-1.ipynb`
- `README.md`
