# PriceIQ: Machine Learning Theory and Concepts

This document delves into the theoretical foundations of the machine learning models and optimization techniques used in the PriceIQ platform.

---

## 1. Supervised Learning: Regression
PriceIQ uses **Supervised Learning**, a branch of AI where the model learns from labeled data. Specifically, it performs **Regression**, which is the task of predicting a continuous numerical value (Demand/Quantity) based on input features (Price, Time, etc.).

Unlike *Classification* (which predicts categories like "Spam" or "Not Spam"), Regression allows us to estimate the exact sales volume at any given price point.

---

## 2. Linear Regression Theory
Linear Regression is the baseline model in PriceIQ. It assumes a linear relationship between the input $X$ and the output $y$.

### The Equation
The model fits a line defined by the equation:
$$y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \dots + \epsilon$$
- **$\beta_0$**: The intercept (base sales).
- **$\beta_1, \beta_2$**: Coefficients that represent the "weight" or importance of each feature (e.g., how much sales drop for every $1 increase in price).
- **$\epsilon$**: The error term (noise).

### Ordinary Least Squares (OLS)
The model is trained using **OLS**, which minimizes the sum of the squares of the vertical deviations (residuals) between each data point and the fitted line.

---

## 3. Gradient Boosting Theory (XGBoost)
Gradient Boosting is a more advanced **Ensemble Method**. Instead of relying on one "strong" model, it combines many "weak" models (Decision Trees) to create a superior predictor.

### How Boosting Works
1.  **Iterative Correction**: It starts by making a simple prediction (the average sales).
2.  **Residual Learning**: The next tree is trained not to predict the sales, but to predict the *errors* (residuals) of the first tree.
3.  **Gradient Descent**: It uses an optimization algorithm called Gradient Descent to minimize the loss function (MSE) after every new tree is added.

### Why Decision Trees?
Decision trees are excellent for pricing because they can capture **non-linearities**. For example, a price hike might have no effect up to $10, but a massive effect at $11 (a "psychological price barrier"). Linear regression misses this; Gradient Boosting catches it.

---

## 4. The Bias-Variance Tradeoff
This is a core concept in ML theory used when tuning models in the **Model Studio**.

-   **Bias (Underfitting)**: The model is too simple (like Linear Regression on complex data). It misses the patterns.
-   **Variance (Overfitting)**: The model is too complex and learns the "noise" or random flukes in your sales data. It performs great on old data but fails on new data.

**PriceIQ Parameters:**
-   `max_depth`: Increasing this allows the model to learn more complex patterns (higher variance).
-   `n_estimators`: More trees generally improve accuracy but increase the risk of overfitting if not regularized.

---

## 5. Optimization Theory: Revenue Maximization
Once the model can predict demand ($D$) for a given price ($P$), PriceIQ performs **Numerical Optimization**.

### The Objective Function
The goal is to maximize the **Revenue Function**:
$$R(P) = P \times D(P)$$

Since $D(P)$ (Demand) is predicted by our ML model, the function $R(P)$ can be complex. PriceIQ uses a **Grid Search Sweep**:
1.  It simulates 50+ price points across a logical range.
2.  It calculates predicted revenue for each.
3.  It identifies the **Global Maximum** — the specific price point where the curve is at its highest.

---

## 6. Evaluation Metrics Theory

### R² (Coefficient of Determination)
Tells us what percentage of the "movement" in sales is explained by the price and time factors. If R² is 0.85, it means 85% of the variation in your sales is predictable by the model.

### RMSE vs. MAE
-   **MAE (Mean Absolute Error)** treats all errors equally. If the model is off by 5 units, the penalty is 5.
-   **RMSE (Root Mean Squared Error)** squares the errors before averaging them. This means **large errors are penalized much more heavily** than small ones. PriceIQ uses RMSE to ensure the model isn't making "huge" mistakes on high-volume products.

---
*Theoretical guide prepared by Antigravity AI.*
