# Lesson 05: Python - Descriptive Statistics, Distributions & Standard Error

## Learning Objectives

In this lesson, you will learn how to use descriptive statistics to understand datasets, analyze distributions, measure variability, and interpret the standard error.

These concepts are essential for a Data Analyst because they help answer questions such as:

- What is the average salary in a company?
- Is the median more representative than the mean?
- How spread out are the values?
- Are there unusually high or low observations?
- Is the data symmetrical or skewed?
- How reliable is the estimated average?
- How does sample size affect the standard error?

By the end of this lesson, you should be able to calculate and interpret important statistical measures using Python, Pandas, NumPy, and Matplotlib.

---

# 1. Dataset Setup

We will use an employee dataset containing salary and department information.

### Import libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```

### Create the dataset

```python
employees = pd.DataFrame({
    "employee_id": range(1, 13),
    "name": [
        "John", "Maria", "George", "Anna",
        "Peter", "Elena", "David", "Sofia",
        "Alex", "Chris", "Laura", "Nikos"
    ],
    "department": [
        "IT", "HR", "IT", "Finance",
        "Marketing", "HR", "Finance", "IT",
        "Marketing", "HR", "IT", "Finance"
    ],
    "salary": [
        55000, 42000, 65000, 60000,
        38000, 45000, 72000, 50000,
        41000, 48000, 58000, 68000
    ]
})
```

### Inspect the dataset

```python
print(employees.head())
print(employees.shape)
print(employees.info())
print(employees.describe())
```

**Expected results:**

- 12 employees
- 4 columns of employee information, plus the index
- Salary values ranging from €38,000 to €72,000

---

# 2. Descriptive Statistics

Descriptive statistics summarize the main characteristics of a dataset.

Instead of looking at every individual observation, we use statistical measures to understand the data more quickly.

The main categories are:

1. Measures of central tendency
2. Measures of variability
3. Measures of position

## 2.1 Mean

The mean is the arithmetic average.

Formula:

$$
\[
\text{Mean} = \frac{\sum x_i}{n}
\]
$$

In Python:

```python
mean_salary = employees["salary"].mean()

print(mean_salary)
```

**Interpretation:**

The mean represents the average salary across all employees.

The mean is sensitive to extreme values. For example, one employee earning an unusually high salary can increase the average significantly.

## 2.2 Median

The median is the middle value after sorting the observations.

```python
median_salary = employees["salary"].median()

print(median_salary)
```

The median is less sensitive to extreme values than the mean.

For example, consider these salaries:

```python
salaries = [30000, 35000, 40000, 45000, 200000]

print(np.mean(salaries))
print(np.median(salaries))
```

The unusually high salary increases the mean, while the median remains representative of the middle observation.

**Data Analyst tip:** When analyzing income, salaries, or house prices, compare the mean and median. A large difference can indicate skewness or extreme observations.

## 2.3 Mode

The mode is the most frequently occurring value.

```python
mode_salary = employees["salary"].mode()

print(mode_salary)
```

You can also calculate the mode of a categorical column:

```python
print(employees["department"].mode())
```

A dataset can have:

- One mode
- Multiple modes
- No repeated values

Pandas returns a Series because there may be more than one mode.

## 2.4 Minimum, Maximum and Range

```python
minimum_salary = employees["salary"].min()
maximum_salary = employees["salary"].max()

salary_range = maximum_salary - minimum_salary

print("Minimum:", minimum_salary)
print("Maximum:", maximum_salary)
print("Range:", salary_range)
```

The range measures the difference between the highest and lowest values.

However, it only considers two observations, so it does not describe the overall distribution very well.

---

# 3. Measures of Variability

Central tendency tells us where the values are concentrated.

Variability tells us how spread out the values are.

Two departments can have the same average salary but very different salary distributions.

## 3.1 Variance

Variance measures the average squared distance from the mean.

```python
salary_variance = employees["salary"].var()

print(salary_variance)
```

Pandas uses sample variance by default (`ddof=1`).

You can calculate population variance using:

```python
population_variance = employees["salary"].var(ddof=0)

print(population_variance)
```

The distinction matters:

- Sample variance estimates the variance of a larger population.
- Population variance describes the variance of the entire population.

## 3.2 Standard Deviation

Standard deviation measures how far values typically spread from the mean.

```python
salary_std = employees["salary"].std()

print(salary_std)
```

Standard deviation is expressed in the same unit as the original data.

For salaries, the standard deviation is expressed in euros.

**Interpretation:**

- Low standard deviation: values are relatively close to the mean.
- High standard deviation: values are more spread out.

Remember: standard deviation measures variability among individual observations. Standard error measures uncertainty in an estimated statistic.

---

# 4. Percentiles and Quartiles

Percentiles tell us the position of a value relative to the rest of the dataset.

For example:

- 25th percentile: 25% of observations are at or below this value.
- 50th percentile: the median.
- 75th percentile: 75% of observations are at or below this value.

## 4.1 Calculate Percentiles

```python
q1 = employees["salary"].quantile(0.25)
q2 = employees["salary"].quantile(0.50)
q3 = employees["salary"].quantile(0.75)

print("Q1:", q1)
print("Q2:", q2)
print("Q3:", q3)
```

You can calculate several percentiles together:

```python
percentiles = employees["salary"].quantile([0.10, 0.25, 0.50, 0.75, 0.90])

print(percentiles)
```

## 4.2 Interquartile Range (IQR)

The IQR measures the spread of the middle 50% of observations.

Formula:

\[
IQR = Q3 - Q1
\]

```python
iqr = q3 - q1

print(iqr)
```

The IQR is useful for detecting potential outliers.

### Detect potential outliers using IQR

The standard IQR rule defines:

$$
\[
Lower\ Bound = Q1 - 1.5 \times IQR
\]
$$

$$
\[
Upper\ Bound = Q3 + 1.5 \times IQR
\]
$$

```python
lower_bound = q1 - 1.5 * iqr
upper_bound = q3 + 1.5 * iqr

outliers = employees[
    (employees["salary"] < lower_bound) |
    (employees["salary"] > upper_bound)
]

print(outliers)
```

An observation outside these boundaries is a potential outlier, not automatically an error.

Always investigate the business context before removing observations.

---

# 5. The describe() Method

Pandas provides a convenient method for generating descriptive statistics.

```python
employees["salary"].describe()
```

For the complete dataset:

```python
employees.describe()
```

Typical output includes:

| Statistic | Meaning |
|---|---|
| count | Number of non-null observations |
| mean | Average |
| std | Standard deviation |
| min | Minimum |
| 25% | First quartile |
| 50% | Median |
| 75% | Third quartile |
| max | Maximum |

For categorical columns:

```python
employees["department"].describe()
```

This returns information such as the number of unique values, the most frequent value, and its frequency.

---

# 6. Understanding Distributions

A distribution describes how values are spread across different ranges.

Understanding distributions is important because two datasets can have the same mean but very different shapes.

## 6.1 Histogram

A histogram groups numerical values into intervals called bins.

```python
plt.figure(figsize=(8, 5))

plt.hist(employees["salary"], bins=6)

plt.title("Employee Salary Distribution")
plt.xlabel("Salary")
plt.ylabel("Number of Employees")

plt.show()
```

A histogram helps you identify:

- Where values are concentrated
- Whether the distribution is symmetrical
- Whether the data is skewed
- Whether there are gaps or unusual observations

The number of bins affects how the distribution appears. Try different values when exploring a dataset.

## 6.2 Symmetrical Distribution

A symmetrical distribution has approximately similar shapes on both sides of its center.

In a perfectly symmetrical unimodal distribution:

\[
Mean = Median = Mode
\]

A normal distribution is a well-known example.

## 6.3 Right-Skewed Distribution

A right-skewed distribution has a longer tail toward higher values.

Common examples include:

- Personal income
- House prices
- Customer spending
- Order values

In many right-skewed distributions:

\[
Mean > Median
\]

A small number of very high values can pull the mean upward.

## 6.4 Left-Skewed Distribution

A left-skewed distribution has a longer tail toward lower values.

In many left-skewed distributions:

\[
Mean < Median
\]

This can occur when most observations are relatively high but a few unusually low values create a tail on the left.

---

# 7. Skewness and Kurtosis

You can measure distribution shape using Pandas.

## 7.1 Skewness

Skewness measures the asymmetry of a distribution.

```python
salary_skewness = employees["salary"].skew()

print(salary_skewness)
```

General interpretation:

| Skewness | Interpretation |
|---|---|
| Around 0 | Approximately symmetrical |
| Positive | Right-skewed |
| Negative | Left-skewed |

These are general guidelines, not strict classification rules. Interpretation depends on sample size and the shape of the data.

## 7.2 Kurtosis

Kurtosis describes aspects of the distribution's tails and its tendency to produce extreme observations.

```python
salary_kurtosis = employees["salary"].kurt()

print(salary_kurtosis)
```

Pandas calculates excess kurtosis:

- Around 0: similar kurtosis to a normal distribution
- Positive: heavier tails than a normal distribution
- Negative: lighter tails than a normal distribution

Do not interpret kurtosis as simply measuring how tall or flat a histogram looks.

---

# 8. Boxplots

A boxplot provides a visual summary of a numerical distribution.

```python
plt.figure(figsize=(8, 5))

plt.boxplot(employees["salary"])

plt.title("Salary Boxplot")
plt.ylabel("Salary")

plt.show()
```

A boxplot displays:

- Median
- First quartile (Q1)
- Third quartile (Q3)
- Interquartile range
- Potential outliers

### Compare salaries by department

```python
departments = employees["department"].unique()

salary_groups = [
    employees.loc[
        employees["department"] == department,
        "salary"
    ]
    for department in departments
]

plt.figure(figsize=(9, 5))

plt.boxplot(salary_groups, tick_labels=departments)

plt.title("Salary Distribution by Department")
plt.xlabel("Department")
plt.ylabel("Salary")

plt.show()
```

This helps you compare both the central salary level and the spread of salaries across departments.

---

# 9. Standard Deviation vs Standard Error

This is one of the most important concepts in this lesson.

Standard deviation and standard error are related, but they answer different questions.

## 9.1 Standard Deviation (SD)

Standard deviation measures how spread out individual observations are.

Question it answers:

**How much do individual salaries vary around the average salary?**

```python
sd = employees["salary"].std()

print(sd)
```

## 9.2 Standard Error (SE)

Standard error measures the estimated variability of a statistic across repeated samples.

For the sample mean:

$$
\[
SE = \frac{s}{\sqrt{n}}
\]
$$

Where:

- \(s\) = sample standard deviation
- \(n\) = sample size

In Python:

```python
sample_std = employees["salary"].std()
sample_size = employees["salary"].count()

standard_error = sample_std / np.sqrt(sample_size)

print(standard_error)
```

**Interpretation:**

The standard error estimates how much the sample mean would vary from sample to sample under the sampling assumptions.

It does not describe how much individual salaries vary.

## 9.3 Why Does Sample Size Matter?

As sample size increases, the standard error generally decreases.

```python
sample_std = 10000

for n in [10, 25, 50, 100, 500, 1000]:
    se = sample_std / np.sqrt(n)

    print(f"Sample size: {n}, Standard Error: {se:.2f}")
```

The relationship is:

$$
\[
SE \propto \frac{1}{\sqrt{n}}
\]
$$

If the sample size increases by a factor of four, the standard error is reduced by half, assuming the standard deviation remains the same.

This is why larger representative samples generally provide more precise estimates of the population mean.

---

# 10. Confidence Intervals

A confidence interval provides a range of plausible values for a population parameter based on sample data.

For a mean, a common interval is:

$$
\[
\bar{x} \pm t^* \times SE
\]
$$

Where:

- $$\(\bar{x}\)$$ = sample mean
- $$\(t^*\)$$ = critical value from the t-distribution
- $$\(SE\)$$ = standard error

### Calculate a 95% confidence interval

```python
from scipy import stats

salary = employees["salary"].dropna()

mean_salary = salary.mean()
standard_error = stats.sem(salary)

confidence_level = 0.95
degrees_of_freedom = len(salary) - 1

critical_value = stats.t.ppf(
    (1 + confidence_level) / 2,
    degrees_of_freedom
)

margin_of_error = critical_value * standard_error

lower_limit = mean_salary - margin_of_error
upper_limit = mean_salary + margin_of_error

print("Mean:", mean_salary)
print("Standard Error:", standard_error)
print("95% Confidence Interval:", lower_limit, upper_limit)
```

**Interpretation:**

A 95% confidence interval is produced by a procedure that, under its assumptions, captures the true population mean in approximately 95% of repeated samples.

It does not mean there is a 95% probability that the fixed population mean lies inside this particular calculated interval.

### Important assumptions

Confidence intervals require appropriate sampling assumptions.

Consider:

- Is the sample representative?
- Are observations independent?
- Is the sample size sufficient?
- Is the population distribution suitable for the chosen method?

A confidence interval cannot correct a biased or unrepresentative sample.

**Important:** If your dataset contains every employee in the company rather than a sample, you may already have the full population. In that case, a standard error for estimating that company's current average salary may not be meaningful.

---

# 11. Grouped Descriptive Statistics

A Data Analyst often needs to compare metrics across business categories.

For example, we may want to compare salaries between departments.

```python
department_stats = employees.groupby("department")["salary"].agg(
    ["count", "mean", "median", "std", "min", "max"]
)

print(department_stats)
```

You can calculate standard error for each department:

```python
department_se = employees.groupby("department")["salary"].apply(
    lambda x: x.std() / np.sqrt(x.count())
)

print(department_se)
```

You can also build a combined summary:

```python
department_summary = employees.groupby("department").agg(
    employee_count=("salary", "count"),
    average_salary=("salary", "mean"),
    median_salary=("salary", "median"),
    salary_std=("salary", "std"),
    minimum_salary=("salary", "min"),
    maximum_salary=("salary", "max")
)

department_summary["standard_error"] = (
    department_summary["salary_std"] /
    np.sqrt(department_summary["employee_count"])
)

print(department_summary)
```

**Business questions:**

- Which department has the highest average salary?
- Which department has the largest salary variation?
- Which department has the most consistent salaries?
- Are there departments with very small sample sizes?

Be careful when comparing standard errors across departments: sample sizes differ, and a smaller standard error does not necessarily mean less variation among individual salaries.

---

# 12. Practical Example: Sales Distribution

Let's analyze a second dataset containing order amounts.

```python
sales = pd.DataFrame({
    "order_id": range(1, 11),
    "order_amount": [
        100, 150, 200, 250, 300,
        350, 400, 450, 500, 1500
    ]
})
```

Calculate descriptive statistics:

```python
print(sales["order_amount"].describe())
```

Calculate the mean and median:

```python
print("Mean:", sales["order_amount"].mean())
print("Median:", sales["order_amount"].median())
```

Plot the distribution:

```python
plt.figure(figsize=(8, 5))

plt.hist(sales["order_amount"], bins=6)

plt.title("Order Amount Distribution")
plt.xlabel("Order Amount")
plt.ylabel("Number of Orders")

plt.show()
```

Calculate skewness:

```python
print(sales["order_amount"].skew())
```

### Business interpretation

The order amount of 1500 is much higher than the other observations.

It may increase the mean significantly compared with the median.

A Data Analyst should investigate whether this is:

- A genuine high-value order
- A data-entry error
- A special business transaction
- An unusual but valid customer purchase

Do not automatically delete high values.

---

# 13. Common Mistakes

### Mistake 1: Confusing mean and median

The mean is sensitive to extreme values. The median is more robust.

### Mistake 2: Confusing standard deviation and standard error

- Standard deviation describes variation among observations.
- Standard error describes estimated sampling variability of a statistic.

### Mistake 3: Assuming every outlier is an error

An outlier may represent a genuine and important business event.

### Mistake 4: Assuming every distribution is normal

Real-world business data is often skewed.

### Mistake 5: Using the mean without checking the distribution

Always inspect the data before deciding which measure best represents it.

### Mistake 6: Forgetting missing values

Pandas statistical functions generally skip missing values by default. Check the number of valid observations before interpreting results.

```python
print(employees["salary"].isna().sum())
print(employees["salary"].count())
```

### Mistake 7: Treating a confidence interval as a guarantee

Confidence intervals rely on sampling assumptions. A biased sample can produce misleading results.

---

# 14. Practice Exercises

Use the `employees` dataset from Section 1 unless another dataset is specified.

## Exercise 1 — Basic Descriptive Statistics

Calculate:

1. Mean salary
2. Median salary
3. Mode salary
4. Minimum salary
5. Maximum salary
6. Salary range

## Exercise 2 — Variability

Calculate:

1. Sample variance
2. Sample standard deviation
3. Population variance
4. Population standard deviation

Explain the difference between sample and population standard deviation.

## Exercise 3 — Percentiles

Calculate:

1. 10th percentile
2. 25th percentile
3. 50th percentile
4. 75th percentile
5. 90th percentile

What does the 75th percentile tell you about employee salaries?

## Exercise 4 — IQR

Calculate:

1. Q1
2. Q3
3. IQR
4. Lower outlier boundary
5. Upper outlier boundary

Identify potential salary outliers using the IQR method.

## Exercise 5 — describe()

Use `.describe()` to summarize the salary column.

Explain what each statistic represents.

## Exercise 6 — Histogram

Create a histogram of employee salaries.

Try at least two different bin counts.

Explain how changing the number of bins affects the visualization.

## Exercise 7 — Boxplot

Create a boxplot of employee salaries.

Identify the median, quartiles, and any potential outliers.

## Exercise 8 — Skewness

Calculate salary skewness.

Interpret the result.

Does the distribution appear symmetrical, right-skewed, or left-skewed?

## Exercise 9 — Kurtosis

Calculate salary kurtosis.

Explain what the result suggests about the distribution's tails compared with a normal distribution.

## Exercise 10 — Department Analysis

Group employees by department and calculate:

- Employee count
- Mean salary
- Median salary
- Standard deviation
- Minimum salary
- Maximum salary

Which department has the highest average salary?

## Exercise 11 — Standard Error

Calculate the standard error of the overall mean salary using:

\[
SE = \frac{s}{\sqrt{n}}
\]

Explain what this number represents.

## Exercise 12 — Sample Size

Assume the standard deviation is 10,000.

Calculate the standard error for sample sizes:

- 10
- 25
- 50
- 100
- 500

What happens to standard error as sample size increases?

## Exercise 13 — Confidence Interval

Calculate a 95% confidence interval for the mean employee salary using the t-distribution.

Explain the result in plain English.

## Exercise 14 — Compare Mean and Median

Use the sales dataset from Section 12.

Calculate the mean and median order amount.

Explain why they are different.

## Exercise 15 — Outlier Investigation

Using the sales dataset:

1. Calculate Q1 and Q3.
2. Calculate IQR.
3. Identify potential outliers.
4. Calculate the mean before removing any values.
5. Explain what happens to the mean if the high-value order is excluded.

Do not remove the observation without explaining why.

## Exercise 16 — Department Standard Error

Calculate the standard error of average salary for each department.

Which department has the highest standard error?

Explain why a department with a small sample size may have a larger standard error.

## Exercise 17 — Statistical Interpretation

Imagine two departments have the same average salary.

Department A has a standard deviation of 2,000.

Department B has a standard deviation of 12,000.

What does this tell you about the salary distributions?

## Exercise 18 — Business Analysis

Imagine a company asks you to analyze employee salaries.

Write a short analysis answering:

1. What is the average salary?
2. What is the median salary?
3. How spread out are salaries?
4. Is the distribution skewed?
5. Are there potential outliers?
6. Which department has the highest average salary?
7. How confident should management be in the estimated average?

Support your conclusions with Python calculations.

---

# 15. Mini Project — Employee Salary Statistical Analysis

## Scenario

You are working as a Junior Data Analyst.

The HR department wants a statistical overview of employee salaries.

Your task is to prepare a small analytical report using Python.

## Requirements

### Part 1 — Descriptive Statistics

Calculate:

- Mean
- Median
- Mode
- Minimum
- Maximum
- Range
- Variance
- Standard deviation

### Part 2 — Distribution Analysis

Create:

- A histogram
- A boxplot
- A skewness calculation
- A kurtosis calculation

Describe the shape of the salary distribution.

### Part 3 — Outlier Analysis

Calculate:

- Q1
- Q3
- IQR
- Lower boundary
- Upper boundary

Identify potential outliers and explain whether they should be investigated.

### Part 4 — Department Comparison

Create a grouped summary containing:

- Employee count
- Average salary
- Median salary
- Standard deviation
- Standard error
- Minimum salary
- Maximum salary

### Part 5 — Statistical Interpretation

Calculate a 95% confidence interval for the mean salary, assuming the data represents an appropriate sample.

Explain the assumptions and limitations of your estimate.

### Part 6 — Final Report

Write 5–10 sentences summarizing your findings.

Your report should be understandable to someone who does not know Python or statistics.

## Expected Deliverables

- Python script or Jupyter Notebook
- Descriptive statistics table
- Histogram
- Boxplot
- Department comparison table
- Outlier analysis
- Written business interpretation

---

# 16. Quick Cheat Sheet

| Task | Python |
|---|---|
| Mean | `df["salary"].mean()` |
| Median | `df["salary"].median()` |
| Mode | `df["salary"].mode()` |
| Minimum | `df["salary"].min()` |
| Maximum | `df["salary"].max()` |
| Range | `df["salary"].max() - df["salary"].min()` |
| Sample variance | `df["salary"].var()` |
| Population variance | `df["salary"].var(ddof=0)` |
| Sample standard deviation | `df["salary"].std()` |
| Population standard deviation | `df["salary"].std(ddof=0)` |
| 25th percentile | `df["salary"].quantile(0.25)` |
| 50th percentile | `df["salary"].quantile(0.50)` |
| 75th percentile | `df["salary"].quantile(0.75)` |
| Skewness | `df["salary"].skew()` |
| Kurtosis | `df["salary"].kurt()` |
| Summary statistics | `df["salary"].describe()` |
| Standard error | `df["salary"].std() / np.sqrt(df["salary"].count())` |
| Histogram | `plt.hist(df["salary"])` |
| Boxplot | `plt.boxplot(df["salary"])` |

### Important Formulas

**Mean**

$$
\[
\bar{x} = \frac{\sum x_i}{n}
\]
$$

**Range**

$$
\[
Range = Max - Min
\]
$$

**Interquartile Range**

$$
\[
IQR = Q3 - Q1
\]
$$

**Standard Error of the Mean**

$$
\[
SE = \frac{s}{\sqrt{n}}
\]
$$

**95% Confidence Interval for the Mean**

$$
\[
\bar{x} \pm t^* \times SE
\]
$$

---

# Lesson Completion Checklist

Before moving to the next lesson, make sure you can:

- [ ] Calculate mean, median, and mode using Pandas.
- [ ] Explain the difference between mean and median.
- [ ] Calculate variance and standard deviation.
- [ ] Explain the difference between sample and population statistics.
- [ ] Calculate percentiles and quartiles.
- [ ] Calculate and interpret IQR.
- [ ] Identify potential outliers.
- [ ] Create and interpret histograms.
- [ ] Create and interpret boxplots.
- [ ] Explain symmetrical, right-skewed, and left-skewed distributions.
- [ ] Calculate skewness and kurtosis.
- [ ] Explain the difference between standard deviation and standard error.
- [ ] Calculate standard error using NumPy.
- [ ] Explain how sample size affects standard error.
- [ ] Calculate and interpret a confidence interval.
- [ ] Perform descriptive analysis by department.
- [ ] Communicate statistical findings in business language.

---

# What You Should Know as a Data Professional

Descriptive statistics are not just mathematical calculations.

They help you understand the quality, structure, and behavior of business data.

A good Data Analyst should not simply report:

> The average salary is €53,000.

A better analyst asks:

- Is the mean representative of the data?
- Is the median significantly different?
- How much variation exists?
- Are there extreme values?
- Is the distribution skewed?
- How many observations are available?
- Is this the entire population or only a sample?
- How reliable is the estimated average?

The goal is not only to calculate statistics.

**The goal is to understand what the numbers mean and communicate useful business insights.**
