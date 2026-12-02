# Lesson 07: Python - Hypothesis Testing (t-tests, Chi-Square Tests & p-values)

## Overview

In this lesson, we explore **Hypothesis Testing**, one of the most important topics in statistics.

Hypothesis testing helps us determine whether an observed difference, relationship, or pattern in our data provides sufficient statistical evidence to support a conclusion about a population.

For example:

- Is the average salary significantly different from €50,000?
- Does a new marketing campaign increase customer spending?
- Do two website versions have different conversion rates?
- Is customer membership type associated with purchase behavior?
- Did employee productivity improve after training?

We will use Python, Pandas, NumPy, SciPy, and statistical reasoning to answer these questions.

### Learning Objectives

By the end of this lesson, you should be able to:

- Understand null and alternative hypotheses.
- Explain p-values correctly.
- Understand significance levels (alpha).
- Distinguish between one-tailed and two-tailed tests.
- Perform one-sample t-tests.
- Perform independent two-sample t-tests.
- Perform paired t-tests.
- Perform chi-square goodness-of-fit tests.
- Perform chi-square tests of independence.
- Interpret statistical results.
- Understand Type I and Type II errors.
- Distinguish statistical significance from practical significance.
- Communicate statistical findings to business stakeholders.

---

# 1. Python Libraries

We will use the following libraries:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from scipy import stats
```

For multiple hypothesis testing, we will also use:

```python
from statsmodels.stats.multitest import multipletests
```

---

# 2. Introduction to Hypothesis Testing

## What is Hypothesis Testing?

Hypothesis testing is a statistical method used to evaluate a claim about a population using sample data.

Example:

An e-commerce company introduces a new website design.

The company wants to know whether the new design increases average order value.

| Website Design | Average Order Value |
|---|---:|
| Old Design | €50 |
| New Design | €55 |

The new design has a higher observed average.

However, this does not automatically mean that the new design performs better in the population.

The difference could be caused by random variation.

Hypothesis testing helps us evaluate whether the evidence is strong enough to reject a statistical assumption.

## Null Hypothesis (H₀)

The null hypothesis represents the default assumption.

It usually states that:

- There is no difference.
- There is no effect.
- There is no relationship.
- A population parameter equals a specific value.

Example:

H₀: The average order value is the same for both website designs.

## Alternative Hypothesis (H₁)

The alternative hypothesis represents the claim we are looking for evidence to support.

Example:

H₁: The average order value is different between the two website designs.

### Mathematical notation

For a one-sample mean test:

```text
H₀: μ = 50
H₁: μ ≠ 50
```

Where:

- μ represents the population mean.
- H₀ represents the null hypothesis.
- H₁ represents the alternative hypothesis.

## Types of Alternative Hypotheses

| Test Type | Alternative Hypothesis | Meaning |
|---|---|---|
| Two-tailed | μ ≠ 50 | Mean is different from 50 |
| Right-tailed | μ > 50 | Mean is greater than 50 |
| Left-tailed | μ < 50 | Mean is less than 50 |

A two-tailed test checks for differences in either direction.

A one-tailed test checks for a difference in one predefined direction.

The direction must be chosen before examining the results.

---

# 3. Significance Level (Alpha)

The significance level is the threshold we choose before performing a hypothesis test.

The most common value is:

```python
alpha = 0.05
```

This represents a 5% Type I error rate under the assumptions of the test.

Common significance levels:

| Alpha | Significance Level |
|---:|---|
| 0.10 | 10% |
| 0.05 | 5% |
| 0.01 | 1% |

A lower alpha means stronger evidence is required before rejecting the null hypothesis.

---

# 4. Understanding p-values

A p-value measures how unusual the observed test result, or a more extreme result, would be if the null hypothesis were true.

Examples:

| p-value | Interpretation |
|---:|---|
| 0.20 | Not particularly unusual under H₀ |
| 0.04 | Relatively unusual under H₀ |
| 0.001 | Very unusual under H₀ |

## Decision Rule

With a significance level of 0.05:

| Result | Decision |
|---|---|
| p-value ≤ 0.05 | Reject H₀ |
| p-value > 0.05 | Fail to reject H₀ |

Important:

Failing to reject H₀ does not mean that H₀ has been proven true.

It means that the sample does not provide sufficient evidence to reject it at the chosen significance level.

## Common p-value Misinterpretations

A p-value of 0.03 does NOT mean:

- There is a 3% probability that H₀ is true.
- There is a 97% probability that H₁ is true.
- The observed effect is large.
- The result is automatically important for the business.

A p-value is calculated under the assumption that the null hypothesis is true.

---

# 5. T-tests

## What is a t-test?

A t-test is a statistical test used to compare means.

It helps answer questions such as:

- Is average salary different from €50,000?
- Do two departments have different average salaries?
- Did a marketing campaign increase average spending?
- Did customer spending change after a promotion?

There are three important types of t-tests.

| Test | Purpose |
|---|---|
| One-sample t-test | Compare one sample mean against a reference value |
| Independent two-sample t-test | Compare means of two independent groups |
| Paired t-test | Compare two related measurements |

## 5.1 One-Sample t-test

### Business Scenario

A company claims that its employees earn an average salary of €50,000.

We collect a sample of 10 employees.

```python
salaries = [
    48000, 52000, 51000, 47000, 55000,
    49000, 53000, 50000, 46000, 54000
]

print(np.mean(salaries))
```

Expected output:

```text
50500.0
```

The sample mean is €50,500.

We want to determine whether this differs significantly from €50,000.

### Hypotheses

```text
H₀: μ = 50000
H₁: μ ≠ 50000
```

### Python Implementation

```python
t_stat, p_value = stats.ttest_1samp(
    salaries,
    popmean=50000
)

print("T-statistic:", t_stat)
print("P-value:", p_value)
```

Expected output (approximately):

```text
T-statistic: 0.48
P-value: 0.64
```

### Interpretation

- Alpha = 0.05.
- p-value ≈ 0.64.
- 0.64 > 0.05.

Decision: Fail to reject H₀.

Conclusion:

There is insufficient statistical evidence that the population's average salary differs from €50,000.

The sample mean is €50,500, but the observed difference is not statistically significant.

---

## 5.2 Independent Two-Sample t-test

### Business Scenario

An online store wants to compare average order values between customers who used two different website designs.

```python
old_design = [
    45, 50, 48, 52, 47,
    49, 51, 46, 50, 48
]

new_design = [
    55, 58, 52, 60, 57,
    54, 59, 56, 53, 61
]
```

Calculate the means:

```python
print(np.mean(old_design))
print(np.mean(new_design))
```

Expected output:

```text
48.6
56.5
```

The new design has a higher sample average.

### Hypotheses

```text
H₀: μ_old = μ_new
H₁: μ_old ≠ μ_new
```

### Python Implementation

```python
t_stat, p_value = stats.ttest_ind(
    old_design,
    new_design,
    equal_var=False
)

print("T-statistic:", t_stat)
print("P-value:", p_value)
```

We use:

```python
equal_var=False
```

This performs Welch's t-test.

Welch's t-test does not assume equal population variances between the two independent groups.

It is often a sensible default for comparing independent group means.

### Interpretation

The p-value is approximately 0.00001.

Since p-value < 0.05, we reject H₀.

Conclusion:

There is statistically significant evidence that average order values differ between the two website designs.

The new design has the higher sample mean.

However, statistical significance alone does not establish that the new design caused the increase.

The assignment of customers to website versions and other potential sources of bias must also be considered.

---

## 5.3 Paired t-test

### Business Scenario

A company introduces a training program and wants to determine whether employee productivity improves.

We measure the same employees before and after the training.

```python
before = [60, 65, 70, 58, 62, 68, 64, 59]

after = [68, 70, 75, 65, 67, 74, 69, 66]
```

These are paired observations because each employee has two measurements.

### Hypotheses

```text
H₀: Mean difference = 0
H₁: Mean difference ≠ 0
```

### Python Implementation

```python
t_stat, p_value = stats.ttest_rel(
    before,
    after
)

print("T-statistic:", t_stat)
print("P-value:", p_value)
```

### Interpretation

If p-value < 0.05, reject H₀.

Conclusion:

There is statistically significant evidence that average productivity changed after training.

Since the sample average is higher after training, the observed direction is an increase.

Important:

A paired t-test evaluates the mean of the within-person differences.

It should not be confused with an independent two-sample t-test.

---

# 6. Chi-Square Tests

## What is a Chi-Square Test?

A chi-square test is used to analyze categorical count data.

It helps answer questions involving:

- Product categories.
- Payment methods.
- Membership types.
- Marketing campaign responses.
- Customer satisfaction categories.
- Purchase behavior.

Two important chi-square tests are:

1. Chi-square goodness-of-fit test.
2. Chi-square test of independence.

---

## 6.1 Chi-Square Goodness-of-Fit Test

This test evaluates whether observed category frequencies differ from expected frequencies under a specified distribution.

### Business Scenario

A company believes customers choose four product categories equally often.

Observed purchases:

| Category | Observed Purchases |
|---|---:|
| Electronics | 18 |
| Clothing | 22 |
| Home | 27 |
| Sports | 33 |
| Total | 100 |

If all categories are equally popular, the expected number is 25 purchases per category.

### Hypotheses

```text
H₀: All four categories have equal purchase probabilities.

H₁: At least one category has a different purchase probability.
```

### Chi-Square Formula

```text
χ² = Σ ((Observed - Expected)² / Expected)
```

Where:

- Observed = actual frequency.
- Expected = frequency expected under H₀.

### Python Implementation

```python
observed = [18, 22, 27, 33]

expected = [25, 25, 25, 25]

chi2_stat, p_value = stats.chisquare(
    f_obs=observed,
    f_exp=expected
)

print("Chi-square statistic:", chi2_stat)
print("P-value:", p_value)
```

Expected output (approximately):

```text
Chi-square statistic: 6.8
P-value: 0.0789
```

### Interpretation

- Alpha = 0.05.
- p-value ≈ 0.0789.
- 0.0789 > 0.05.

Decision: Fail to reject H₀.

Conclusion:

We do not have sufficient statistical evidence at the 5% significance level to conclude that customer purchases differ from an equal distribution.

This does not prove that the categories are equally popular.

---

## 6.2 Chi-Square Test of Independence

This test determines whether two categorical variables are associated.

### Business Scenario

An online store wants to investigate whether receiving a marketing email is associated with customer purchase behavior.

Observed data:

| | Purchased | Did Not Purchase | Total |
|---|---:|---:|---:|
| Received Email | 50 | 50 | 100 |
| No Email | 20 | 80 | 100 |
| Total | 70 | 130 | 200 |

### Hypotheses

```text
H₀: Email exposure and purchase behavior are independent.

H₁: Email exposure and purchase behavior are associated.
```

### Create a Contingency Table

```python
data = pd.DataFrame(
    {
        "Purchased": [50, 20],
        "Did_not_purchase": [50, 80]
    },
    index=["Received_email", "No_email"]
)

print(data)
```

### Perform the Test

```python
chi2_stat, p_value, dof, expected = stats.chi2_contingency(data)

print("Chi-square statistic:", chi2_stat)
print("P-value:", p_value)
print("Degrees of freedom:", dof)

print("Expected frequencies:")
print(expected)
```

Expected frequencies:

```text
[[35. 65.]
 [35. 65.]]
```

Expected output (approximately):

```text
Chi-square statistic: 18.68
P-value: 0.000015
Degrees of freedom: 1
```

### Interpretation

The p-value is much smaller than 0.05.

Decision: Reject H₀.

Conclusion:

There is statistically significant evidence of an association between receiving a marketing email and purchase behavior.

Important:

Association does not prove causation.

Other factors, such as customer targeting, may influence the observed relationship.

---

# 7. Expected Frequencies in Chi-Square Tests

Expected frequencies are important because the chi-square test compares observed counts against expected counts.

For a test of independence:

```text
Expected Frequency =
(Row Total × Column Total) / Grand Total
```

Example:

```text
Expected =
(100 × 70) / 200

Expected = 35
```

### Important Assumptions

For chi-square tests:

- Data must represent counts, not averages or percentages.
- Observations should be independent.
- Categories should be mutually exclusive for each observation.
- Expected frequencies should generally be sufficiently large.

A common rule of thumb is that expected counts should be at least 5 in most or all cells.

For sparse 2×2 tables, Fisher's exact test may be more appropriate.

---

# 8. Choosing the Correct Statistical Test

| Business Question | Recommended Test |
|---|---|
| Compare one sample mean against a target | One-sample t-test |
| Compare means of two independent groups | Independent t-test |
| Compare before/after measurements for the same people | Paired t-test |
| Compare observed counts with expected proportions | Chi-square goodness-of-fit |
| Test association between two categorical variables | Chi-square test of independence |

### Quick Guide

**Numerical data:**

- One sample vs target → One-sample t-test.
- Two independent groups → Independent t-test.
- Same people measured twice → Paired t-test.

**Categorical data:**

- One categorical variable vs expected distribution → Chi-square goodness-of-fit.
- Two categorical variables → Chi-square independence test.

Always check the assumptions and study design before selecting a test.

---

# 9. Type I and Type II Errors

Hypothesis testing can produce incorrect decisions.

## Type I Error

Rejecting a true null hypothesis.

Example:

Concluding that a marketing campaign works when it actually does not.

The probability of a Type I error is controlled by alpha under the test's assumptions.

## Type II Error

Failing to reject a false null hypothesis.

Example:

Failing to detect a real improvement in campaign performance.

The probability of a Type II error is represented by beta (β).

## Statistical Power

Power is the probability of detecting a specified real effect.

```text
Power = 1 - β
```

Higher statistical power means a greater chance of detecting a real effect of the specified size.

---

# 10. Statistical Significance vs Practical Significance

A statistically significant result is not automatically important for a business.

Example:

A new checkout design increases average order value by €0.10.

The p-value is 0.001.

This may be statistically significant, especially with a very large sample.

However, is €0.10 enough to justify the cost of implementing the new design?

Always consider:

- Effect size.
- Confidence intervals.
- Business impact.
- Implementation cost.
- Sample size.
- Practical importance.

---

# 11. Confidence Intervals

A confidence interval provides a range of plausible values for a population parameter.

Example:

```text
95% Confidence Interval:

[€3.20, €8.50]
```

This represents an estimated range for the population mean difference under the model and sampling assumptions.

For a two-sided test at alpha = 0.05, a 95% confidence interval for the difference that excludes zero corresponds to rejecting the null hypothesis of zero difference.

### Welch Confidence Interval in Python

```python
old = np.array(old_design)
new = np.array(new_design)

n1 = len(old)
n2 = len(new)

mean_diff = np.mean(new) - np.mean(old)

se = np.sqrt(
    np.var(new, ddof=1) / n2 +
    np.var(old, ddof=1) / n1
)

df_num = (
    np.var(new, ddof=1) / n2 +
    np.var(old, ddof=1) / n1
) ** 2

df_den = (
    (np.var(new, ddof=1) / n2) ** 2 / (n2 - 1) +
    (np.var(old, ddof=1) / n1) ** 2 / (n1 - 1)
)

df = df_num / df_den

critical = stats.t.ppf(0.975, df)

lower = mean_diff - critical * se
upper = mean_diff + critical * se

print("Confidence interval:", lower, upper)
```

This calculates a 95% Welch confidence interval for the difference in means (new design minus old design).

---

# 12. Multiple Hypothesis Testing

When performing many statistical tests, the probability of finding at least one false positive increases.

For example, if you perform 20 unrelated tests at alpha = 0.05, the overall false-positive risk can be considerably higher than 5%.

One common correction is the Bonferroni correction.

```text
Adjusted Alpha = Alpha / Number of Tests
```

### Python Implementation

```python
from statsmodels.stats.multitest import multipletests

p_values = [0.01, 0.03, 0.04, 0.20, 0.50]

reject, adjusted_p, _, _ = multipletests(
    p_values,
    alpha=0.05,
    method="bonferroni"
)

print("Adjusted p-values:", adjusted_p)
print("Reject H0:", reject)
```

This is useful when comparing many departments, campaigns, products, or customer segments.

---

# 13. A/B Testing — Real-World Application

### Business Scenario

A company tests two versions of a landing page.

- Version A is the original page.
- Version B is the new page.

The company wants to determine whether the new page improves conversion.

| Version | Visitors | Purchases |
|---|---:|---:|
| A | 500 | 50 |
| B | 500 | 75 |

### Calculate Conversion Rates

```python
conversion_a = 50 / 500
conversion_b = 75 / 500

print(conversion_a)
print(conversion_b)
```

Expected output:

```text
0.10
0.15
```

Version A: 10%.

Version B: 15%.

### Perform Chi-Square Test

```python
conversion_table = [
    [50, 450],
    [75, 425]
]

chi2, p_value, dof, expected = stats.chi2_contingency(
    conversion_table
)

print("Chi-square:", chi2)
print("P-value:", p_value)
```

Expected output (approximately):

```text
Chi-square: 5.78
P-value: 0.016
```

### Interpretation

- H₀: Page version and purchase outcome are independent.
- H₁: Page version and purchase outcome are associated.
- Alpha = 0.05.
- p-value ≈ 0.016.

Since p-value < 0.05, we reject H₀.

Conclusion:

There is statistically significant evidence of an association between website version and conversion outcome.

Version B has the higher observed conversion rate.

Business recommendation:

Version B is a promising candidate, but before implementation, confirm random assignment, evaluate the size and uncertainty of the conversion lift, and consider implementation costs.

---

# 14. Common Mistakes

| Mistake | Correct Approach |
|---|---|
| Saying p-value is the probability H₀ is true | A p-value is calculated assuming H₀ is true |
| Treating p > 0.05 as proof of no effect | Say there is insufficient evidence to reject H₀ |
| Using a t-test for categorical counts | Use an appropriate categorical-data test |
| Using independent t-test for before/after data | Use a paired t-test |
| Assuming association means causation | Consider study design and confounding |
| Ignoring test assumptions | Check independence, distributions and expected counts |
| Reporting only p-values | Include effect size and confidence intervals |
| Testing many hypotheses without adjustment | Consider multiple-testing corrections |

---

# 15. Exercises

Complete the exercises using Python, Pandas, NumPy, and SciPy.

## Exercise 1 — One-Sample t-test

A company claims that average delivery time is 5 days.

```python
delivery_days = [
    4, 5, 6, 5, 4, 7,
    5, 6, 4, 5, 6, 5
]
```

Tasks:

1. Calculate the sample mean.
2. Write H₀ and H₁.
3. Perform a one-sample t-test against 5.
4. Print the t-statistic and p-value.
5. Interpret the result using alpha = 0.05.

## Exercise 2 — Independent t-test

A company compares customer spending between two marketing campaigns.

```python
campaign_a = [
    120, 130, 125, 140,
    135, 128, 132, 138
]

campaign_b = [
    150, 160, 155, 145,
    170, 165, 158, 162
]
```

Tasks:

1. Calculate both sample means.
2. Perform Welch's independent t-test.
3. Write the hypotheses.
4. Interpret the p-value.
5. Which campaign has the higher observed mean?

## Exercise 3 — Paired t-test

A company measures employee productivity before and after training.

```python
before = [50, 55, 60, 58, 52, 57, 54, 59]

after = [55, 58, 65, 61, 56, 60, 57, 64]
```

Tasks:

1. Calculate the average before and after.
2. Calculate each employee's difference.
3. Perform a paired t-test.
4. Interpret the p-value.
5. Explain why an independent t-test would be inappropriate.

## Exercise 4 — Chi-Square Goodness-of-Fit

A company expects equal demand across four products.

```python
observed = [40, 30, 20, 10]

expected = [25, 25, 25, 25]
```

Tasks:

1. Perform a chi-square goodness-of-fit test.
2. Print the test statistic and p-value.
3. Write H₀ and H₁.
4. Interpret the result.

## Exercise 5 — Chi-Square Independence

A company investigates whether membership type is associated with purchase behavior.

| Membership | Purchased | Did Not Purchase |
|---|---:|---:|
| Premium | 80 | 20 |
| Standard | 50 | 50 |

Tasks:

1. Create a Pandas DataFrame.
2. Perform a chi-square test of independence.
3. Print expected frequencies.
4. Interpret the p-value.
5. Explain why the test does not prove membership causes purchases.

## Exercise 6 — Choose the Correct Test

Choose the best statistical test for each situation:

1. Comparing average salary against a target of €40,000.
2. Comparing average sales between two unrelated stores.
3. Comparing customer satisfaction before and after a service improvement, measured on the same customers using a numerical score.
4. Checking whether payment methods follow a specified distribution.
5. Checking whether customer membership type is associated with subscription renewal.

## Exercise 7 — Interpret p-values

For each result, alpha = 0.05.

| Test | p-value |
|---|---:|
| A | 0.001 |
| B | 0.030 |
| C | 0.050 |
| D | 0.080 |
| E | 0.700 |

Tasks:

1. Which tests are statistically significant under the p ≤ alpha rule?
2. Which tests fail to reject H₀?
3. Why is a p-value of 0.70 not proof that H₀ is true?
4. Why does a p-value of 0.001 not automatically mean the business effect is large?

## Exercise 8 — A/B Test Interpretation

A website A/B test produces:

| Metric | Version A | Version B |
|---|---:|---:|
| Visitors | 2,000 | 2,000 |
| Purchases | 200 | 250 |
| Conversion Rate | 10% | 12.5% |

A statistical test returns p-value = 0.018.

Write a short report for a marketing manager containing:

1. The observed conversion rates.
2. The hypotheses.
3. The statistical decision.
4. The business interpretation.
5. One limitation of the analysis.

---

# 16. Mini Project — Marketing Campaign Performance Analysis

## Project Overview

You are a Data Analyst at an e-commerce company.

The marketing team wants to understand whether different campaigns are associated with purchase behavior and whether average customer spending differs between campaign groups.

Create the following dataset:

```python
customers = pd.DataFrame({
    "customer_id": range(1, 21),

    "campaign": [
        "A", "A", "A", "A", "A",
        "A", "A", "A", "A", "A",
        "B", "B", "B", "B", "B",
        "B", "B", "B", "B", "B"
    ],

    "purchased": [
        "Yes", "No", "Yes", "No", "Yes",
        "No", "Yes", "No", "Yes", "No",
        "Yes", "Yes", "No", "Yes", "Yes",
        "No", "Yes", "No", "Yes", "Yes"
    ],

    "spending": [
        120, 0, 150, 0, 180,
        0, 140, 0, 160, 0,
        200, 180, 0, 220, 190,
        0, 210, 0, 230, 170
    ]
})
```

## Part A — Data Exploration

1. Display the first five rows.
2. Calculate the number of customers per campaign.
3. Calculate the purchase rate per campaign.
4. Calculate average spending per campaign.

## Part B — Categorical Analysis

5. Create a contingency table for campaign and purchase outcome.
6. Perform a chi-square test of independence.
7. Interpret the p-value.

## Part C — Numerical Analysis

8. Compare average spending between campaigns using Welch's t-test.
9. Report both sample means.
10. Interpret the p-value.

Important:

The spending variable contains zero for non-purchasers.

Decide whether you want to compare spending across:

- All assigned customers.
- Only customers who purchased.

These are different business questions, and the interpretation of the t-test changes accordingly.

## Part D — Business Report

Write a short report answering:

- Which campaign performed better in the sample?
- Is there evidence of a difference in purchase behavior?
- Is there evidence of a difference in spending?
- What additional information would you want before recommending a campaign?

Your report should communicate the statistical evidence and business implications clearly.

---

# 17. Statistical Testing Cheat Sheet

| Goal | Python Function |
|---|---|
| One-sample t-test | `stats.ttest_1samp()` |
| Independent t-test | `stats.ttest_ind()` |
| Paired t-test | `stats.ttest_rel()` |
| Chi-square goodness-of-fit | `stats.chisquare()` |
| Chi-square independence | `stats.chi2_contingency()` |
| Mean | `np.mean()` |
| Sample standard deviation | `np.std(x, ddof=1)` |
| t-distribution critical value | `stats.t.ppf()` |
| Multiple testing correction | `multipletests()` |

## Decision Rule

```python
alpha = 0.05

if p_value <= alpha:
    print("Reject H0")
else:
    print("Fail to reject H0")
```

## Statistical Reporting Template

When presenting results, include:

1. Business question.
2. Null and alternative hypotheses.
3. Statistical test selected.
4. Test statistic.
5. P-value.
6. Decision at the chosen alpha.
7. Business interpretation.
8. Limitations and assumptions.

---

# Lesson Completion Checklist

By the end of this lesson, you should be able to:

- [ ] Understand null and alternative hypotheses.
- [ ] Explain p-values correctly.
- [ ] Understand significance levels and Type I/II errors.
- [ ] Perform a one-sample t-test.
- [ ] Perform an independent t-test.
- [ ] Perform a paired t-test.
- [ ] Perform a chi-square goodness-of-fit test.
- [ ] Perform a chi-square test of independence.
- [ ] Select the correct statistical test.
- [ ] Explain statistical vs practical significance.
- [ ] Communicate findings to a business stakeholder.

---

# What's Next?

## Python Lesson 08: Statistical Inference — Confidence Intervals, A/B Testing & Experiment Design

In the next lesson, we will cover:

- Confidence intervals in greater depth.
- One-proportion and two-proportion tests.
- A/B test design.
- Sample size calculations.
- Statistical power.
- Effect sizes.
- Practical experiment analysis.
- Communicating statistical results to stakeholders.

---

**Lesson 07 Complete — Hypothesis Testing**

Keep practicing, question your assumptions, and always connect statistical results to real business decisions.
