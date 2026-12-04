# Lesson 09: Python - Linear & Logistic Regression (Assumptions, Model Fitting and Interpretation)

## Overview

In this lesson, we explore two fundamental statistical and machine-learning models used:

1. **Linear Regression** — predicts continuous numerical values.
2. **Logistic Regression** — predicts the probability of a binary outcome.

We will use Python, pandas, NumPy, matplotlib and scikit-learn to fit models, interpret coefficients, evaluate performance and understand model assumptions.

These techniques are widely used in:
- Sales forecasting
- Revenue prediction
- Customer behavior analysis
- Customer churn prediction
- Marketing analytics
- Fraud detection
- Business performance analysis

### Learning Objectives

By the end of this lesson, you should be able to:

- Understand regression vs classification.
- Explain simple and multiple linear regression.
- Fit linear regression models using scikit-learn.
- Interpret coefficients and intercepts.
- Understand residuals and least squares.
- Recognize linear regression assumptions.
- Understand logistic regression.
- Fit logistic regression models.
- Interpret log-odds and odds ratios.
- Understand logistic regression assumptions.
- Evaluate regression and classification models.
- Perform train/test splitting.
- Recognize overfitting and data leakage.
- Explain model results in business language.

---

# Part 1 — Understanding Regression

## 1. What Is Regression?

Regression is a statistical and machine-learning technique used to understand relationships between variables and make predictions.

Imagine you work as a Data Analyst for an e-commerce company.

Your manager asks:

"Can we predict how much revenue a customer might generate based on how much time they spend on our website?"

You have historical data:

| Customer | Website Minutes | Revenue (€) |
|---|---:|---:|
| A | 5 | 20 |
| B | 10 | 35 |
| C | 15 | 50 |
| D | 20 | 65 |
| E | 25 | 80 |

There appears to be a relationship: customers who spend more time on the website tend to generate more revenue.

We can use regression to estimate this relationship.

## 2. Regression vs Classification

There are two important types of predictive problems.

### Regression

Regression predicts a numerical value.

Examples:
- Predicting monthly revenue.
- Predicting customer spending.
- Predicting house prices.
- Predicting delivery time.

### Classification

Classification predicts a category.

Examples:
- Predicting whether a customer will purchase.
- Predicting whether a customer will churn.
- Predicting whether a transaction is fraudulent.

| Feature | Linear Regression | Logistic Regression |
|---|---|---|
| Problem type | Regression | Classification |
| Output | Numerical value | Probability between 0 and 1 |
| Example | Revenue = €75 | Purchase probability = 75% |
| Target variable | Continuous | Binary in standard logistic regression |
| Typical metrics | MAE, RMSE, R² | Accuracy, precision, recall, F1, ROC-AUC |

**Important:** Despite its name, logistic regression is primarily used for classification, not for predicting continuous numerical values.

---

# Part 2 — Linear Regression

## 3. What Is Linear Regression?

Linear regression estimates the relationship between one or more independent variables (features) and a continuous dependent variable (target).

For example:

- Independent variable (X): Website time in minutes.
- Dependent variable (Y): Customer revenue.

The simplest linear regression model is:

$$
\hat{y}=b_0+b_1x
$$

Where:

- $\hat{y}$: predicted value.
- $b_0$: intercept.
- $b_1$: coefficient or slope.
- $x$: input feature.

### Understanding the Intercept

The intercept is the predicted value of Y when X equals zero.

### Understanding the Coefficient

The coefficient represents the expected change in predicted Y for a one-unit increase in X.

For example, suppose our fitted model is:

$$
\widehat{Revenue}=5+3x
$$

Interpretation:

- Intercept = 5: predicted revenue is €5 when website time is zero minutes.
- Coefficient = 3: each additional minute is associated with €3 higher predicted revenue, according to the model.

If a customer spends 10 minutes:

$$
\widehat{Revenue}=5+3(10)=35
$$

The predicted revenue is €35.

## 4. How Does Linear Regression Find the Best Line?

The model tries to find the line that best represents the relationship between X and Y.

It does this by minimizing the sum of squared residuals.

A residual is the difference between an actual value and its predicted value.

$$
Residual=y-\hat{y}
$$

Example:

| Actual Revenue | Predicted Revenue | Residual |
|---:|---:|---:|
| €20 | €19 | 1 |
| €35 | €34 | 1 |
| €50 | €49 | 1 |
| €65 | €64 | 1 |
| €80 | €79 | 1 |

A residual can be positive or negative.

The ordinary least squares method minimizes:

$$
SSE=\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

Why square the residuals?

- Negative and positive errors cannot cancel each other out.
- Large errors receive a larger penalty.
- It creates a mathematical optimization problem.

## 5. Simple Linear Regression with Python

Let's build our first model.

### Step 1: Create the Dataset

```python
import pandas as pd

data = {
    "website_minutes": [5, 10, 15, 20, 25, 30, 35, 40],
    "revenue": [20, 35, 50, 65, 80, 95, 110, 125]
}

df = pd.DataFrame(data)

print(df)
```

### Step 2: Visualize the Relationship

```python
import matplotlib.pyplot as plt

plt.scatter(
    df["website_minutes"],
    df["revenue"]
)

plt.xlabel("Website Minutes")
plt.ylabel("Revenue (€)")
plt.title("Website Time vs Revenue")

plt.show()
```

We can visually inspect whether the relationship appears approximately linear.

### Step 3: Define X and y

In machine learning:

- `X` contains the independent variables (features).
- `y` contains the dependent variable (target).

```python
X = df[["website_minutes"]]
y = df["revenue"]
```

Notice that `X` uses double brackets because scikit-learn expects a two-dimensional feature structure.

### Step 4: Fit the Model

```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()

model.fit(X, y)
```

What does `.fit()` do?

It learns the model coefficients from the training data.

### Step 5: Interpret the Coefficients

```python
print("Intercept:", model.intercept_)
print("Coefficient:", model.coef_[0])
```

Expected output:

```text
Intercept: 5.0
Coefficient: 3.0
```

Our fitted model is:

$$
\widehat{Revenue}=5+3\times WebsiteMinutes
$$

Interpretation:

- The intercept is €5.
- Each additional website minute is associated with €3 higher predicted revenue.

This is an estimated association, not proof that spending more time on the website causes a customer to spend more money.

### Step 6: Make Predictions

```python
new_customer = pd.DataFrame({
    "website_minutes": [10, 20, 30]
})

predictions = model.predict(new_customer)

print(predictions)
```

Expected output:

```text
[35. 65. 95.]
```

We predict:

| Website Minutes | Predicted Revenue |
|---:|---:|
| 10 | €35 |
| 20 | €65 |
| 30 | €95 |

### Step 7: Calculate Residuals

```python
df["predicted_revenue"] = model.predict(X)

df["residual"] = (
    df["revenue"] - df["predicted_revenue"]
)

print(df)
```

Residuals help us understand how far the predictions are from the observed values.

---

## 6. Multiple Linear Regression

So far, we have used only one independent variable.

But real business problems usually involve several variables.

Imagine we want to predict house prices using:

- House size.
- Number of bedrooms.
- House age.

This is called **multiple linear regression**.

The model has one target and multiple features.

$$
\hat{y}=b_0+b_1x_1+b_2x_2+\dots+b_kx_k
$$

Each coefficient represents the expected change in the predicted target for a one-unit increase in that feature, holding the other included features constant.

### Example Dataset

```python
import pandas as pd

houses = pd.DataFrame({
    "size_sqm": [50, 70, 90, 110, 130, 150, 170, 190],
    "bedrooms": [1, 2, 2, 3, 3, 4, 4, 5],
    "age_years": [30, 25, 20, 18, 15, 10, 8, 5],
    "price": [120000, 155000, 190000, 220000,
              260000, 310000, 350000, 400000]
})
```

### Fit a Multiple Regression Model

```python
from sklearn.linear_model import LinearRegression

X = houses[["size_sqm", "bedrooms", "age_years"]]
y = houses["price"]

model = LinearRegression()

model.fit(X, y)
```

### Interpret the Coefficients

```python
coefficients = pd.DataFrame({
    "feature": X.columns,
    "coefficient": model.coef_
})

print("Intercept:", model.intercept_)
print(coefficients)
```

How to interpret the output:

- `size_sqm`: estimated change in price for one additional square metre, holding bedrooms and age constant.
- `bedrooms`: estimated change in price for one additional bedroom, holding the other features constant.
- `age_years`: estimated change in price for one additional year of age, holding the other features constant.

A negative age coefficient, for example, would indicate that older houses are associated with lower predicted prices, after accounting for the other included features.

**Important:** These coefficients describe relationships in the fitted model. They do not automatically establish causal effects.

---

# Part 3 — Linear Regression Assumptions

## 7. Why Do Assumptions Matter?

Linear regression can produce coefficients even when its assumptions are violated.

However, violations can make the model unreliable, distort standard errors, or reduce predictive performance.

The assumptions are especially important when we want to interpret coefficients and perform statistical inference.

### Assumption 1: Linearity

The relationship between the predictors and the expected target should be linear in the model parameters.

Example:

If house size increases, house price might increase approximately linearly over the range being studied.

But if the relationship is curved, a straight-line model may not fit it well.

**How to check:**
- Scatterplots.
- Residual plots.
- Domain knowledge.

### Assumption 2: Independence of Errors

The model errors should be independent.

This can be a problem with:
- Time-series observations.
- Repeated measurements from the same customer.
- Multiple observations from the same household.
- Clustered data.

For example, today's sales may be related to yesterday's sales. Treating every day as independent may produce misleading uncertainty estimates.

**How to check:**
- Understand how the data was collected.
- Inspect residuals over time.
- Consider autocorrelation diagnostics for time-series data.

### Assumption 3: Homoscedasticity

Homoscedasticity means the residuals have approximately constant variance across the range of fitted values.

When variance is not constant, we call it **heteroscedasticity**.

Why does this matter?

- Ordinary least squares coefficients may still be unbiased under the other relevant assumptions.
- Standard errors and statistical tests can be unreliable if heteroscedasticity is ignored.
- Prediction uncertainty may vary across observations.

Possible approaches:
- Robust standard errors for inference.
- Transformations when appropriate.
- Weighted least squares in suitable cases.

### Assumption 4: Residual Normality

For conventional small-sample hypothesis tests and confidence intervals in linear regression, residuals are often assumed to be approximately normally distributed.

Important distinction:

**The target variable itself does not need to be normally distributed.**

We are discussing the model errors, conditional on the predictors.

How to check:
- Histogram of residuals.
- Q-Q plot.
- Residual diagnostics.

Normality is not required for ordinary least squares to calculate coefficients or make predictions. Its importance is mainly for exact small-sample inference under the classical model.

### Assumption 5: No Perfect Multicollinearity

In multiple regression, predictors should not be perfectly linearly dependent on each other.

Example:

Suppose we include:
- House size in square metres.
- House size in square feet.

These contain exactly the same information.

The model cannot uniquely estimate separate coefficients for both.

High, but not perfect, correlation between predictors is called **multicollinearity**.

It can lead to:
- Unstable coefficients.
- Large standard errors.
- Difficulty interpreting individual predictors.

One diagnostic is the Variance Inflation Factor (VIF).

### Assumption 6: No Highly Influential Unexplained Observations

Extreme observations can strongly influence the fitted model.

We should investigate:
- Outliers in the target.
- Unusual combinations of predictor values.
- High-leverage observations.
- Influential observations.

Do not automatically delete unusual observations. First determine whether they are errors, legitimate rare cases, or important business events.

### Quick Assumption Summary

| Assumption | What It Means | How to Investigate |
|---|---|---|
| Linearity | Correct linear functional form | Scatterplots, residual plots |
| Independence | Errors are independent | Data design, residual sequence |
| Homoscedasticity | Constant error variance | Residuals vs fitted |
| Residual normality | Errors approximately normal for classical inference | Histogram, Q-Q plot |
| No perfect multicollinearity | Predictors are not perfectly redundant | Correlations, VIF |
| No influential unexplained observations | No single observation dominates the fit | Leverage, Cook's distance |

**Remember:** Assumptions are not a checklist that automatically proves a model is good. They are diagnostic tools that help us understand whether the model and its statistical conclusions are appropriate.

---

# Part 4 — Logistic Regression

## 8. What Is Logistic Regression?

Logistic regression predicts the probability of an event occurring.

Let's imagine an e-commerce company wants to predict whether a customer purchases.

Our target variable is:

| Customer | Purchased |
|---|---:|
| A | 0 |
| B | 1 |
| C | 0 |
| D | 1 |
| E | 1 |

Where:

- `1` = customer purchased.
- `0` = customer did not purchase.

This is a binary classification problem.

We want to estimate:

$$
P(Y=1\mid X)
$$

In other words:

"What is the probability that a customer purchases, given their characteristics?"

## 9. How Logistic Regression Works

Logistic regression uses the logistic (sigmoid) function to transform a linear combination of features into a probability between 0 and 1.

$$
P(Y=1\mid x)=\frac{1}{1+e^{-(\beta_0+\beta_1x)}}
$$

The output is a probability.

For example:

| Customer | Predicted Probability |
|---|---:|
| A | 0.15 |
| B | 0.35 |
| C | 0.72 |
| D | 0.90 |

A common classification threshold is 0.5:

- Probability greater than or equal to 0.5 → predict class 1.
- Probability below 0.5 → predict class 0.

The threshold can be adjusted depending on business needs.

**Important:** A predicted probability of 0.90 does not mean the model is 90% accurate. It means the model estimates a 90% probability of the positive outcome for that observation.

## 10. Fit Logistic Regression with Python

Let's build a model that predicts whether a customer purchases based on website time.

### Step 1: Create the Dataset

```python
import pandas as pd

data = {
    "website_minutes": [
        2, 3, 4, 5, 6, 7, 8, 9, 10, 11,
        12, 13, 14, 15, 16, 17, 18, 19, 20, 21
    ],
    "purchased": [
        0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        1, 1, 1, 1, 1, 1, 1, 1, 1, 1
    ]
}

df = pd.DataFrame(data)

print(df.head())
```

### Step 2: Define X and y

```python
X = df[["website_minutes"]]
y = df["purchased"]
```

### Step 3: Fit the Model

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression()

model.fit(X, y)
```

### Step 4: Make Predictions

```python
new_customers = pd.DataFrame({
    "website_minutes": [5, 10, 15, 20]
})

predictions = model.predict(new_customers)

print(predictions)
```

The output contains predicted classes:

- `0` means predicted not to purchase.
- `1` means predicted to purchase.

### Step 5: Get Probabilities

```python
probabilities = model.predict_proba(new_customers)

print(probabilities)
```

The two columns represent:

1. Probability of class 0.
2. Probability of class 1.

For example, a result such as:

```text
[[0.90, 0.10],
 [0.65, 0.35],
 [0.30, 0.70],
 [0.10, 0.90]]
```

would mean the model estimates the probability of purchase as 10%, 35%, 70%, and 90%, respectively.

These numbers are illustrative. Actual values depend on the fitted model and dataset.

## 11. Interpret Logistic Regression Coefficients

In linear regression, a coefficient represents a change in the predicted target for a one-unit increase in a feature, holding other features constant.

In logistic regression, coefficients operate on the **log-odds** scale.

A positive coefficient increases the predicted log-odds of class 1.

A negative coefficient decreases the predicted log-odds of class 1.

### What Are Odds?

If the probability of purchasing is 0.8:

$$
Odds=\frac{0.8}{1-0.8}=4
$$

The odds are 4 to 1.

### Odds Ratio

We can exponentiate a logistic regression coefficient to obtain an odds ratio.

$$
Odds\ Ratio=e^{\beta}
$$

Example:

Suppose a fitted coefficient for website time is 0.4.

$$
e^{0.4}\approx1.49
$$

Interpretation:

For each additional minute on the website, the estimated odds of purchasing are multiplied by approximately 1.49, holding other features constant.

That is approximately a 49% increase in odds per additional minute.

**Very important:** This is a change in odds, not a 49% increase in probability.

### Extract Coefficients in Python

```python
import numpy as np
import pandas as pd

coefficients = pd.DataFrame({
    "feature": X.columns,
    "coefficient": model.coef_[0],
    "odds_ratio": np.exp(model.coef_[0])
})

print("Intercept:", model.intercept_[0])
print(coefficients)
```

Interpretation guide:

| Coefficient | Meaning |
|---|---|
| Positive | Higher feature value increases log-odds of class 1 |
| Negative | Higher feature value decreases log-odds of class 1 |
| Zero | No change in log-odds |
| Odds ratio > 1 | Odds increase |
| Odds ratio < 1 | Odds decrease |
| Odds ratio = 1 | No change in odds |

---

# Part 5 — Logistic Regression Assumptions

## 12. Important Assumptions

Logistic regression has different assumptions from linear regression.

### 1. Binary Target for Standard Binary Logistic Regression

The target should represent two possible outcomes, usually encoded as 0 and 1.

Examples:
- Purchased / Not purchased.
- Churned / Not churned.
- Fraud / Not fraud.
- Approved / Not approved.

Multiclass outcomes require a different classification approach, such as multinomial logistic regression.

### 2. Independent Observations

Each observation should be independent under the standard model.

For example, if the same customer appears in your dataset multiple times, those rows may be correlated.

Ignoring this structure can lead to misleading standard errors and conclusions.

### 3. Linearity Between Continuous Predictors and Log-Odds

This is a very important distinction.

Logistic regression does not assume that the probability itself changes linearly with each predictor.

Instead, standard logistic regression assumes a linear relationship between continuous predictors and the log-odds of the outcome.

If this assumption is violated, we may need:
- Transformations.
- Polynomial terms.
- Splines.
- Other nonlinear models.

### 4. No Perfect Multicollinearity

Predictors should not be perfectly linearly dependent.

For example, including both:
- Age in years.
- Age in months.

without a reason creates redundant information.

### 5. Sufficient Data and No Complete Separation

The dataset should contain enough observations and examples of both classes.

A problem called *complete separation* occurs when a feature or combination of features perfectly separates the two outcomes.

This can cause ordinary logistic regression coefficient estimates to become extremely large or unstable.

Regularization or specialized estimation methods may help.

### 6. No Extremely Influential Unexplained Observations

Unusual observations can influence coefficient estimates.

Investigate data quality, unusual predictor combinations, and model diagnostics rather than automatically deleting records.

### Logistic Regression vs Linear Regression Assumptions

| Assumption | Linear Regression | Logistic Regression |
|---|---|---|
| Target | Continuous | Binary in standard binary model |
| Linearity | Expected target vs predictors | Log-odds vs predictors |
| Independent observations | Yes | Yes |
| Constant error variance | Important for classical inference | Not a standard assumption |
| Normally distributed residuals | Relevant for classical small-sample inference | Not required |
| No perfect multicollinearity | Yes | Yes |
| Sufficient sample information | Important | Important |

---

# Part 6 — Evaluate Model Performance

## 13. Evaluate Linear Regression

Fitting a model is not enough. We must evaluate how well it predicts.

We will use three important metrics.

### Mean Absolute Error (MAE)

MAE calculates the average absolute difference between actual and predicted values.

$$
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|
$$

A lower MAE means smaller average absolute prediction errors.

### Mean Squared Error (MSE)

MSE calculates the average squared prediction error.

$$
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

Large errors receive a stronger penalty because the errors are squared.

### Root Mean Squared Error (RMSE)

RMSE is the square root of MSE.

$$
RMSE=\sqrt{MSE}
$$

It uses the same units as the target variable.

### R-squared (R²)

R² measures the proportion of variation in the target explained by the model relative to a baseline that predicts the evaluation sample mean.

$$
R^2=1-\frac{SSE}{SST}
$$

Interpretation:

- R² = 1: perfect fit on the evaluated data.
- R² = 0: no improvement over the mean-prediction baseline.
- R² below 0: worse than that baseline on the evaluated data.

R² does not prove that the model is correct or that predictors cause the target to change.

### Calculate the Metrics

```python
from sklearn.metrics import (
    mean_absolute_error,
    mean_squared_error,
    r2_score
)

y_pred = model.predict(X)

mae = mean_absolute_error(y, y_pred)
mse = mean_squared_error(y, y_pred)
rmse = mse ** 0.5
r2 = r2_score(y, y_pred)

print("MAE:", mae)
print("MSE:", mse)
print("RMSE:", rmse)
print("R2:", r2)
```

Use these metrics with the linear regression model from Part 2, not the logistic regression model.

## 14. Evaluate Logistic Regression

For classification, we use different metrics.

Imagine the model predicts whether a customer will purchase.

| Actual | Predicted | Result |
|---|---|---|
| 1 | 1 | True Positive |
| 0 | 0 | True Negative |
| 0 | 1 | False Positive |
| 1 | 0 | False Negative |

### Confusion Matrix

The confusion matrix summarizes these four outcomes.

### Accuracy

$$
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
$$

Accuracy measures the percentage of correct predictions.

### Precision

$$
Precision=\frac{TP}{TP+FP}
$$

Of all customers predicted to purchase, how many actually purchased?

### Recall

$$
Recall=\frac{TP}{TP+FN}
$$

Of all customers who actually purchased, how many did the model identify?

### F1-score

$$
F1=2\times\frac{Precision\times Recall}{Precision+Recall}
$$

F1 is the harmonic mean of precision and recall.

### ROC-AUC

ROC-AUC measures how well the model ranks positive cases above negative cases across classification thresholds.

A higher AUC generally indicates better ranking performance.

### Calculate Classification Metrics

```python
from sklearn.metrics import (
    confusion_matrix,
    classification_report,
    accuracy_score,
    roc_auc_score
)

y_pred = model.predict(X)
y_prob = model.predict_proba(X)[:, 1]

print(confusion_matrix(y, y_pred))
print(classification_report(y, y_pred))
print("Accuracy:", accuracy_score(y, y_pred))
print("ROC-AUC:", roc_auc_score(y, y_prob))
```

Use this code with the logistic regression model from Part 4.

**Important:** These are training-set metrics because we fitted and evaluated on the same observations. They are not reliable estimates of performance on new customers. We will correct this with a train/test split.

## 15. Choosing a Classification Threshold

A probability threshold determines how we convert predicted probabilities into classes.

The default threshold in `predict()` is commonly 0.5 for binary logistic regression.

But different businesses have different priorities.

For example, fraud detection may prioritize recall because missing fraudulent transactions is expensive.

A marketing campaign may prioritize precision because contacting customers has a cost.

We can change the threshold ourselves:

```python
probabilities = model.predict_proba(X)[:, 1]

custom_threshold = 0.30

custom_predictions = (
    probabilities >= custom_threshold
).astype(int)
```

Lowering the threshold usually increases positive predictions, which may increase recall but also increase false positives.

The right threshold depends on the costs and benefits of different errors.

---

# Part 7 — Train/Test Split and Overfitting

## 16. Why Do We Need a Train/Test Split?

A common mistake is to train and evaluate a model using exactly the same data.

The model has already seen those observations.

It may perform very well on them but perform poorly on new data.

We call this a problem of poor generalization.

We usually split our dataset into:

- Training set: used to fit the model.
- Test set: used to evaluate performance on unseen observations.

A common split is:
- 80% training.
- 20% testing.

### Linear Regression Train/Test Example

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, r2_score

X = houses[["size_sqm", "bedrooms", "age_years"]]
y = houses["price"]

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)

model = LinearRegression()

model.fit(X_train, y_train)

y_pred = model.predict(X_test)

print("MAE:", mean_absolute_error(y_test, y_pred))
print("R2:", r2_score(y_test, y_pred))
```

### Logistic Regression Train/Test Example

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, roc_auc_score

X = df[["website_minutes"]]
y = df["purchased"]

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y
)

model = LogisticRegression()

model.fit(X_train, y_train)

y_pred = model.predict(X_test)
y_prob = model.predict_proba(X_test)[:, 1]

print(classification_report(y_test, y_pred))
print("ROC-AUC:", roc_auc_score(y_test, y_prob))
```

`stratify=y` helps preserve the class proportions in both sets. It is particularly useful when the positive class is relatively uncommon.

For time-series data, a random split is often inappropriate. Use a chronological split so future observations do not leak into the training data.

## 17. What Is Overfitting?

Overfitting happens when a model learns patterns that are specific to its training data, including noise, instead of learning relationships that generalize.

For example:

| Model | Training Performance | Test Performance |
|---|---|---|
| Model A | Very good | Very good |
| Model B | Excellent | Poor |
| Model C | Poor | Poor |

Model B may be overfitting.

Model C may be underfitting.

Model A generalizes better.

Ways to reduce overfitting:
- Use appropriate train/test splits.
- Apply cross-validation.
- Reduce unnecessary features.
- Use regularization.
- Collect more representative data.
- Avoid data leakage.

## 18. What Is Data Leakage?

Data leakage happens when information that would not be available at prediction time enters the training process.

Example:

You want to predict whether a customer will churn next month.

But one of your features is `account_cancelled_date`, which is only known after the customer cancels.

The model may achieve impressive results, but it is using information from the future.

Other examples:
- Scaling the entire dataset before splitting it.
- Including the target or a direct derivative of it among the features.
- Using future sales data to predict past sales.

A good rule:

**Every feature must be available at the moment when the prediction will actually be made.**

For preprocessing, fit transformations on the training data only, then apply them to the test data. Scikit-learn pipelines help prevent this type of leakage.

---

# Part 8 — A Practical Data Analyst Workflow

## 19. How to Approach a Regression Problem

When you receive a new business dataset, follow this workflow:

1. **Understand the business question.** What are you trying to predict?
2. **Identify the target variable.** Is it continuous or categorical?
3. **Explore and clean the data.** Check missing values, duplicates, data types, outliers and unusual values.
4. **Select relevant features.** Use business knowledge and exploratory analysis. Avoid information that would not be available at prediction time.
5. **Split the data.** Separate training and testing observations before fitting preprocessing transformations.
6. **Fit the model.** Use `LinearRegression` or `LogisticRegression`.
7. **Evaluate the model.** Select metrics appropriate for the problem.
8. **Interpret the results.** Explain coefficients, predictions, limitations and business implications.

## 20. Important Practical Considerations

Before you use a model in a real project, remember:

**Feature scaling:** Linear regression using ordinary least squares does not generally require feature scaling. Logistic regression can benefit from scaling, particularly when using regularization or features with very different magnitudes.

**Categorical features:** You cannot directly use arbitrary text categories as numerical features. Encode them appropriately, for example with `OneHotEncoder`.

**Missing values:** Most scikit-learn regression estimators do not accept missing values directly. Handle them using an appropriate imputation strategy.

**Regularization:** Linear and logistic regression can both use regularization to help control overly large coefficients. Scikit-learn provides `Ridge`, `Lasso`, and regularized `LogisticRegression`.

**Multicollinearity:** Strongly correlated predictors can make individual coefficients difficult to interpret, even when predictions remain reasonably accurate.

**Causation:** A predictive relationship does not automatically mean one variable causes another.

---

# Part 9 — Exercises

Complete the exercises using Python, pandas, NumPy, matplotlib and scikit-learn.

## Exercise 1 — Identify the Problem Type

For each business question, decide whether you would use linear regression or logistic regression.

1. Predict a customer's annual spending.
2. Predict whether a customer will churn.
3. Predict the price of an apartment.
4. Predict whether a transaction is fraudulent.
5. Predict monthly company revenue.
6. Predict whether a customer will subscribe.

## Exercise 2 — Interpret a Linear Regression Model

A fitted model is:

$$
\widehat{Sales}=200+15\times AdvertisingSpend
$$

Where advertising spend is measured in hundreds of euros.

Answer:

1. What is the intercept?
2. What is the coefficient?
3. What does the coefficient mean?
4. What is the predicted sales value when advertising spend is 10 units?
5. Does the coefficient prove that advertising causes higher sales?

## Exercise 3 — Fit a Linear Regression Model

Use this dataset:

```python
import pandas as pd

df = pd.DataFrame({
    "advertising_spend": [1, 2, 3, 4, 5, 6, 7, 8],
    "sales": [220, 240, 260, 280, 300, 320, 340, 360]
})
```

Tasks:

1. Define X and y.
2. Fit a `LinearRegression` model.
3. Print the intercept.
4. Print the coefficient.
5. Predict sales for advertising spend of 10.
6. Calculate residuals.
7. Plot actual observations and the fitted line.

## Exercise 4 — Multiple Linear Regression

Use the following dataset:

```python
houses = pd.DataFrame({
    "size": [50, 60, 70, 80, 90, 100, 110, 120],
    "bedrooms": [1, 1, 2, 2, 2, 3, 3, 4],
    "age": [30, 25, 22, 20, 18, 15, 10, 8],
    "price": [120000, 135000, 155000, 175000,
              195000, 225000, 255000, 290000]
})
```

Tasks:

1. Fit a multiple linear regression model.
2. Print all coefficients.
3. Interpret the size coefficient.
4. Interpret the age coefficient.
5. Predict the price of a house with 95 square metres, 3 bedrooms and 12 years of age.
6. Explain why coefficients should be interpreted while holding other features constant.

## Exercise 5 — Linear Regression Assumptions

Explain the following in your own words:

1. Linearity.
2. Independence of errors.
3. Homoscedasticity.
4. Residual normality.
5. Multicollinearity.

Then answer:

- Which assumption can be investigated using a residuals-versus-fitted plot?
- Which assumption can be investigated using a Q-Q plot?
- Why can multicollinearity make coefficient interpretation difficult?

## Exercise 6 — Logistic Regression

Use this dataset:

```python
df = pd.DataFrame({
    "website_minutes": [2, 4, 6, 8, 10, 12, 14, 16, 18, 20],
    "purchased": [0, 0, 0, 0, 0, 1, 1, 1, 1, 1]
})
```

Tasks:

1. Define X and y.
2. Fit `LogisticRegression`.
3. Predict classes.
4. Calculate predicted probabilities.
5. Predict whether a customer spending 15 minutes on the website will purchase.
6. Explain what a probability of 0.80 means.

## Exercise 7 — Interpret Logistic Regression Coefficients

Suppose a logistic regression model produces:

```text
Feature: website_minutes
Coefficient: 0.30
```

Tasks:

1. Is the relationship positive or negative?
2. Calculate the odds ratio.
3. Interpret the odds ratio.
4. Explain why a 35% increase in odds does not mean a 35-percentage-point increase in probability.

## Exercise 8 — Logistic Regression Assumptions

Explain:

1. Why should observations be independent?
2. What does linearity in the log-odds mean?
3. Why is perfect multicollinearity a problem?
4. What is complete separation?
5. Does logistic regression require normally distributed residuals?

## Exercise 9 — Evaluate a Linear Regression Model

You have the following actual and predicted values:

```python
actual = [100, 120, 140, 160, 180]

predicted = [110, 115, 145, 150, 190]
```

Tasks:

1. Calculate the residuals.
2. Calculate MAE.
3. Calculate MSE.
4. Calculate RMSE.
5. Explain what a lower RMSE means.
6. Explain what R² measures.

## Exercise 10 — Classification Metrics

A classification model produces:

- True Positives = 80
- True Negatives = 90
- False Positives = 20
- False Negatives = 10

Tasks:

1. Calculate accuracy.
2. Calculate precision.
3. Calculate recall.
4. Calculate F1-score.
5. Explain which metric would be especially important when missing a positive case is very costly.

## Exercise 11 — Train/Test Split

Using either regression dataset:

1. Split the data into 80% training and 20% testing.
2. Fit the model on the training data.
3. Make predictions on the test data.
4. Calculate appropriate evaluation metrics.
5. Explain why evaluating on training data alone can be misleading.

## Exercise 12 — Identify the Mistake

For each situation, identify the problem.

1. A model predicts next month's churn using a feature that records whether the customer has already cancelled.
2. A logistic regression model is evaluated only on its training data.
3. A linear regression model has a funnel-shaped residual plot.
4. A model includes house size in both square metres and square feet.
5. An analyst says that a high R² proves a predictor causes the target to change.

---

# Part 10 — Mini Project: Predict Customer Purchase Behavior

## Business Scenario

You work as a Data Analyst for an e-commerce company.

The marketing team wants to understand what influences customer purchases.

You receive a dataset containing:

- Customer age.
- Website time.
- Number of pages visited.
- Previous purchases.
- Whether the customer purchased during the current session.

### Step 1: Create the Dataset

```python
import pandas as pd

data = {
    "age": [
        22, 25, 31, 35, 28, 42, 45, 29, 33, 38,
        24, 27, 40, 36, 30, 48, 50, 26, 34, 41
    ],
    "website_minutes": [
        5, 8, 12, 15, 10, 20, 22, 9, 14, 18,
        6, 11, 19, 16, 13, 25, 27, 7, 17, 21
    ],
    "pages_visited": [
        2, 3, 5, 6, 4, 8, 9, 3, 5, 7,
        2, 4, 8, 6, 5, 10, 11, 2, 7, 9
    ],
    "previous_purchases": [
        0, 0, 1, 2, 1, 3, 4, 0, 1, 2,
        0, 1, 3, 2, 1, 5, 4, 0, 2, 3
    ],
    "purchased": [
        0, 0, 0, 1, 0, 1, 1, 0, 1, 1,
        0, 0, 1, 1, 0, 1, 1, 0, 1, 1
    ]
}

df = pd.DataFrame(data)

print(df.head())
```

### Step 2: Exploratory Data Analysis

Tasks:

1. Inspect the dataset using `.head()`, `.info()` and `.describe()`.
2. Check missing values.
3. Check duplicates.
4. Calculate the purchase rate.
5. Compare average website time between purchasers and non-purchasers.
6. Explore the relationship between pages visited and purchasing.

### Step 3: Fit Logistic Regression

Tasks:

1. Define your features and target.
2. Split the dataset into training and testing sets.
3. Use `stratify=y` when splitting.
4. Fit a `LogisticRegression` model.
5. Predict classes.
6. Predict probabilities.

### Step 4: Interpret the Model

Tasks:

1. Print the coefficients.
2. Calculate odds ratios.
3. Identify which features have positive coefficients.
4. Identify which features have negative coefficients.
5. Explain what the coefficients mean in business language.

### Step 5: Evaluate Performance

Calculate:

- Confusion matrix.
- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC, if both classes are represented in the test set.

**Important:** This is a very small illustrative dataset. Its test results will be unstable and should not be treated as evidence of real-world predictive performance. In a real project, we would need substantially more representative observations.

### Step 6: Write a Business Report

Answer these questions:

1. Which features appear associated with purchase behavior?
2. How well does the model predict purchases?
3. Which metric is most relevant to the marketing team?
4. What are the limitations of this dataset?
5. What additional data would improve the model?
6. Would you recommend using this model in production?

---

# Part 11 — Cheat Sheet

## Linear Regression

| Concept | Meaning |
|---|---|
| Target | Continuous numerical variable |
| Feature | Independent variable |
| Intercept | Predicted target when features are zero |
| Coefficient | Expected target change for one-unit feature increase, holding other features constant |
| Residual | Actual value minus predicted value |
| MAE | Average absolute prediction error |
| MSE | Average squared prediction error |
| RMSE | Square root of MSE |
| R² | Proportion of variation explained relative to the mean baseline |

## Logistic Regression

| Concept | Meaning |
|---|---|
| Target | Binary outcome in standard binary logistic regression |
| Probability | Estimated chance of class 1 |
| Coefficient | Change in log-odds |
| Odds Ratio | Exponentiated coefficient |
| Threshold | Cutoff used to classify probabilities |
| Accuracy | Overall proportion of correct predictions |
| Precision | Correct positive predictions / predicted positives |
| Recall | Correct positive predictions / actual positives |
| F1-score | Harmonic mean of precision and recall |
| ROC-AUC | Ranking ability across classification thresholds |

## Important Python Functions

| Function | Purpose |
|---|---|
| `LinearRegression()` | Create linear regression model |
| `LogisticRegression()` | Create logistic regression model |
| `.fit()` | Train a model |
| `.predict()` | Generate predictions |
| `.predict_proba()` | Generate class probabilities |
| `.coef_` | Retrieve coefficients |
| `.intercept_` | Retrieve intercept |
| `train_test_split()` | Split data |
| `mean_absolute_error()` | Calculate MAE |
| `mean_squared_error()` | Calculate MSE |
| `r2_score()` | Calculate R² |
| `confusion_matrix()` | Create confusion matrix |
| `classification_report()` | Calculate classification metrics |
| `roc_auc_score()` | Calculate ROC-AUC |

---

# Lesson Completion Checklist

- [ ] I understand regression vs classification.
- [ ] I understand simple linear regression.
- [ ] I understand multiple linear regression.
- [ ] I can fit a linear regression model.
- [ ] I can interpret intercepts and coefficients.
- [ ] I understand residuals.
- [ ] I know the main linear regression assumptions.
- [ ] I understand logistic regression.
- [ ] I can fit a logistic regression model.
- [ ] I can interpret log-odds and odds ratios.
- [ ] I understand logistic regression assumptions.
- [ ] I can calculate model performance metrics.
- [ ] I understand train/test splitting.
- [ ] I understand overfitting and data leakage.
- [ ] I can explain model results to a non-technical stakeholder.

---


**End of Lesson 09 — Linear & Logistic Regression**

Take your time with the exercises. The most important skill is not simply knowing how to call `.fit()`, but being able to explain what your model learned, whether its assumptions are reasonable, how well it generalizes, and what its predictions mean for the business.
