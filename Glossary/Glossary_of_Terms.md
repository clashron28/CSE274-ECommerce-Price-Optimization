# PriceIQ: Glossary of Terms

This document provides a detailed explanation of the technical, data science, and domain-specific terms used throughout the PriceIQ platform.

---

## 1. General Technical Terms

### Full-Stack Architecture
A software design that includes both the **Frontend** (what the user sees) and the **Backend** (the logic and data processing).

### React 18
A popular JavaScript library for building user interfaces. It allows developers to create reusable UI components that update efficiently when data changes.

### FastAPI
A modern, high-performance web framework for building APIs with Python. It is known for its speed and automatic documentation (Swagger).

### Vite 5
A build tool that provides a faster and leaner development experience for modern web projects. It handles things like hot module replacement (live updates while coding).

### Zustand
A small, fast, and scalable state management solution for React. It helps keep the application's data (like the current dataset or model metrics) consistent across different pages.

### WebSockets
A communication protocol that allows for a persistent connection between the browser and the server. PriceIQ uses WebSockets to "stream" live training progress so the user can see updates in real-time.

### Tailwind CSS
A utility-first CSS framework used for styling the application. It allows for rapid design and consistent spacing/colors.

### REST API
A standard way for the frontend to communicate with the backend. For example, when you upload a CSV, the frontend sends it to a "REST endpoint" on the server.

---

## 2. Data Science & Machine Learning Terms

### Linear Regression
A simple ML algorithm that models the relationship between two variables by fitting a straight line to the data. In PriceIQ, it's used to see how changes in price linearly affect demand.

### Gradient Boosting (XGBoost)
A powerful "ensemble" machine learning technique that builds multiple decision trees sequentially. Each tree tries to correct the errors of the previous one. It is highly effective for complex, non-linear pricing data.

### R² (R-Squared)
A statistical measure that represents the proportion of the variance for a dependent variable (demand) that's explained by an independent variable (price). 
*   **1.0**: Perfect prediction.
*   **0.8+**: Very strong model.
*   **< 0.5**: Weak model.

### RMSE (Root Mean Squared Error)
A measure of the average magnitude of the error. It tells you, on average, how many units away your prediction is from the actual value. Lower is better.

### MAE (Mean Absolute Error)
Similar to RMSE, but it gives an average of the absolute differences between predicted and actual values. It is often easier to interpret in "real-world" units.

### Feature Engineering
The process of transforming raw data into meaningful inputs for a machine learning model. Examples in PriceIQ include extracting "Hour of Day" or "Month" from a transaction date.

### Train/Test Split
The practice of dividing a dataset into two parts: one to train the model and one to test its accuracy on "unseen" data. Usually, an 80/20 split is used.

### Overfitting
A common problem where a model learns the "noise" in the training data so well that it fails to generalize to new, real-world data.

---

## 3. E-commerce & Pricing Terms

### UnitPrice
The price at which a single unit of a product is sold. In the UCI dataset, this is the target variable we seek to optimize.

### Demand (Quantity)
The number of units sold. PriceIQ predicts how this number will change if you change the `UnitPrice`.

### Price Elasticity of Demand (PED)
A measure of how sensitive customers are to a change in price. 
*   **Elastic**: A small price change leads to a large change in demand.
*   **Inelastic**: Customers keep buying even if the price goes up.

### Revenue Curve
A graph showing how total revenue (Price × Quantity) changes across different price points. It usually looks like an inverted "U," where the peak is the optimal price.

### Profit-Maximizing Price
The price point where the difference between Total Revenue and Total Cost is the highest. This is often different from the "Revenue-Maximizing" price.

### StockCode / SKU
A unique identifier for each product. SKU stands for "Stock Keeping Unit."

### UCI Online Retail Dataset
A famous open-source dataset containing 541,909 transactions from a UK-based retailer. It is used globally to benchmark e-commerce ML models.

---
*Glossary curated by Antigravity AI.*
