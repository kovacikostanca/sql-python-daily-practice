
# Lesson 08: Python - A/B Testing, Sample Size & Confidence Intervals

## Overview

In this lesson, we will learn how data analysts use statistical methods to evaluate experiments and make data-driven business decisions.

A/B testing is widely used in:
- E-commerce
- Marketing campaigns
- Product development
- Website optimization
- User experience research
- Conversion rate optimization

By the end of this lesson, you will be able to compare two versions of a product or website, calculate confidence intervals, perform statistical tests, estimate sample sizes, and communicate experiment results.

### Learning Objectives

You will learn how to:

- Understand the fundamentals of A/B testing.
- Calculate conversion rates and percentage lift.
- Understand confidence intervals.
- Calculate confidence intervals for conversion rates.
- Compare two conversion rates using a two-proportion z-test.
- Interpret p-values correctly.
- Calculate the required sample size for an experiment.
- Understand statistical power.
- Design a reliable A/B test.
- Analyze experimental results using Python.
- Translate statistical results into business recommendations.

---

# 1. What Is A/B Testing?

A/B testing is an experiment in which we compare two versions of something to determine which performs better.

For example, imagine an e-commerce company wants to improve its checkout page.

It creates two versions:

- **Version A:** The existing checkout page (control group).
- **Version B:** A redesigned checkout page (treatment group).

Users are randomly assigned to one of the two groups.

We then compare their behavior.

| Group | Visitors | Purchases |
|---|---:|---:|
| A | 1,000 | 100 |
| B | 1,000 | 120 |

Our goal is to determine whether Version B genuinely improves conversion or whether the observed difference could be explained by random variation.

## 1.1 Control and Treatment Groups

**Control group (A):**
- Receives the existing experience.
- Acts as the baseline for comparison.

**Treatment group (B):**
- Receives the new experience.
- Allows us to measure the impact of the change.

## 1.2 Hypotheses

Before conducting an experiment, we define two hypotheses.

**Null hypothesis (H₀):**

There is no difference between the conversion rates.

$$\
H_0:p_A=p_B
\$$

**Alternative hypothesis (H₁):**

There is a difference between the conversion rates.

$$\
H_1:p_A\neq p_B
\$$

This is a two-sided test.

We can also use a one-sided hypothesis when we have a justified directional question, such as whether B increases conversion:

$$\
H_1:p_B>p_A
\$$

The choice must be made before examining the results.

---

# 2. Conversion Rate and Lift

A conversion rate measures the percentage of visitors who complete a desired action.

$$\
Conversion\ Rate=\frac{Conversions}{Visitors}
\$$

Using our example:

| Group | Visitors | Purchases | Conversion Rate |
|---|---:|---:|---:|
| A | 1,000 | 100 | 10% |
| B | 1,000 | 120 | 12% |

Version B has a higher observed conversion rate.

But how much higher?

## 2.1 Absolute Lift

Absolute lift is the difference between the two conversion rates.

$$\
Absolute\ Lift=p_B-p_A
\$$

$$\
12\%-10\%=2\ percentage\ points
\$$

Version B improves conversion by **2 percentage points**.

Important: percentage points and percentages are not the same thing.

## 2.2 Relative Lift

Relative lift measures the percentage increase compared with the original conversion rate.

$$\
Relative\ Lift=\frac{p_B-p_A}{p_A}\times100
\$$

$$\
\frac{0.12-0.10}{0.10}\times100=20\%
\$$

Version B has a **20% relative increase** in conversion.

## 2.3 Calculate Conversion Rates Using Python

```python
import pandas as pd

data = {
    "group": ["A", "B"],
    "visitors": [1000, 1000],
    "purchases": [100, 120]
}

df = pd.DataFrame(data)

df["conversion_rate"] = (
    df["purchases"] / df["visitors"]
)

print(df)
```

Expected output:

```text
  group  visitors  purchases  conversion_rate
0     A      1000        100             0.10
1     B      1000        120             0.12
```

Calculate the lift:

```python
rate_a = df.loc[df["group"] == "A", "conversion_rate"].iloc[0]
rate_b = df.loc[df["group"] == "B", "conversion_rate"].iloc[0]

absolute_lift = rate_b - rate_a

relative_lift = (
    (rate_b - rate_a) / rate_a
) * 100

print("Absolute lift:", absolute_lift)
print("Relative lift:", relative_lift)
```

Expected output:

```text
Absolute lift: 0.02
Relative lift: 20.0
```

---

# 3. Confidence Intervals

A confidence interval gives us a range of plausible values for an unknown population parameter, based on our sample.

For example, we observe a conversion rate of 10%.

Does that mean the true conversion rate is exactly 10%?

Not necessarily.

Our sample may not perfectly represent the entire population.

A confidence interval helps us express the uncertainty around our estimate.

## 3.1 What Does a 95% Confidence Interval Mean?

A 95% confidence interval means that if we repeatedly collected samples and constructed intervals using the same method, approximately 95% of those intervals would contain the true population parameter.

It does **not** mean there is a 95% probability that the true parameter lies inside one already calculated frequentist interval.

## 3.2 Confidence Interval for a Conversion Rate

For a proportion, we can use the Wilson confidence interval.

The Wilson method generally performs better than the simple normal approximation, especially with small samples or proportions near 0 or 1.

We can calculate it using `statsmodels`.

```python
from statsmodels.stats.proportion import proportion_confint

conversions = 100
visitors = 1000

lower, upper = proportion_confint(
    count=conversions,
    nobs=visitors,
    alpha=0.05,
    method="wilson"
)

print("Lower:", lower)
print("Upper:", upper)
```

The result is approximately:

```text
Lower: 0.082
Upper: 0.120
```

Interpretation:

The estimated conversion rate is 10%, and its 95% Wilson confidence interval is approximately 8.2%–12.0%.

## 3.3 Calculate Confidence Intervals for Both Groups

```python
from statsmodels.stats.proportion import proportion_confint

results = []

for group, conversions, visitors in [
    ("A", 100, 1000),
    ("B", 120, 1000)
]:
    lower, upper = proportion_confint(
        count=conversions,
        nobs=visitors,
        alpha=0.05,
        method="wilson"
    )

    results.append({
        "group": group,
        "conversion_rate": conversions / visitors,
        "ci_lower": lower,
        "ci_upper": upper
    })

ci_df = pd.DataFrame(results)

print(ci_df)
```

This allows us to see the uncertainty around each group's conversion rate.

**Important:** Comparing the overlap of two separate confidence intervals is not the correct formal test of whether two conversion rates differ. For that, we should calculate a confidence interval for the difference or perform an appropriate hypothesis test.

## 3.4 Confidence Interval for the Difference Between Two Proportions

We are interested in:

$$\
p_B-p_A
\$$

A confidence interval for this difference directly evaluates whether the observed improvement is compatible with zero.

For a simple approximate unpooled Wald interval:

$$\
SE=\sqrt{
\frac{p_A(1-p_A)}{n_A}+
\frac{p_B(1-p_B)}{n_B}
}
\$$

$$\
CI=(p_B-p_A)\pm1.96\times SE
\$$

Python:

```python
import numpy as np

p_a = 100 / 1000
p_b = 120 / 1000

n_a = 1000
n_b = 1000

difference = p_b - p_a

se = np.sqrt(
    (p_a * (1 - p_a) / n_a) +
    (p_b * (1 - p_b) / n_b)
)

lower = difference - 1.96 * se
upper = difference + 1.96 * se

print("Difference:", difference)
print("Lower:", lower)
print("Upper:", upper)
```

Expected output, approximately:

```text
Difference: 0.02
Lower: -0.0074
Upper: 0.0474
```

Interpretation:

The estimated improvement is 2 percentage points, but the 95% confidence interval ranges from approximately -0.74 to +4.74 percentage points.

Because the interval includes zero, the data do not establish a statistically significant difference at the conventional 5% level using this approximate method.

For a more robust interval, we can use the Newcombe method in `statsmodels`.

```python
from statsmodels.stats.proportion import confint_proportions_2indep

lower, upper = confint_proportions_2indep(
    count1=120,
    nobs1=1000,
    count2=100,
    nobs2=1000,
    compare="diff",
    method="newcomb",
    alpha=0.05
)

print(lower, upper)
```

Here the difference is calculated as B minus A.

---

# 4. Two-Proportion Z-Test

A two-proportion z-test helps us determine whether two population proportions are statistically different.

It is useful for comparing:
- Website conversion rates.
- Email click-through rates.
- Purchase rates.
- Registration rates.
- Subscription rates.

## 4.1 Significance Level (Alpha)

The significance level is usually represented by:

$$\
\alpha=0.05
\$$

It represents the probability of a Type I error under the null hypothesis, assuming the test assumptions hold.

A Type I error occurs when we reject a true null hypothesis.

Common significance levels:

| Alpha | Significance Level |
|---|---|
| 0.10 | 10% |
| 0.05 | 5% |
| 0.01 | 1% |

We choose alpha before analyzing the results.

## 4.2 What Is a P-value?

The p-value measures how unusual our observed test statistic, or something more extreme, would be if the null hypothesis were true and the test assumptions held.

It does not tell us the probability that the null hypothesis is true.

A common decision rule is:

- If p-value < alpha: reject H₀.
- If p-value >= alpha: fail to reject H₀.

We should say "fail to reject" rather than "accept the null hypothesis."

## 4.3 Perform a Two-Proportion Z-Test

We can use `proportions_ztest` from `statsmodels`.

```python
import numpy as np
from statsmodels.stats.proportion import proportions_ztest

conversions = np.array([100, 120])
visitors = np.array([1000, 1000])

z_stat, p_value = proportions_ztest(
    count=conversions,
    nobs=visitors,
    alternative="two-sided"
)

print("Z-statistic:", z_stat)
print("P-value:", p_value)
```

Expected result, approximately:

```text
Z-statistic: -1.43
P-value: 0.153
```

The negative z-statistic occurs because the groups are supplied in A-then-B order.

The p-value is what matters for the two-sided test.

## 4.4 Interpret the Result

Our p-value is approximately 0.153.

Our significance level is 0.05.

Since:

$$\
0.153>0.05
\$$

We fail to reject the null hypothesis.

**Business interpretation:**

Version B has a higher observed conversion rate (12% versus 10%). However, the available evidence is not strong enough to conclude that the population conversion rates are different at the 5% significance level.

This does not prove that the two versions perform identically.

---

# 5. Sample Size

One of the most important parts of A/B testing happens before the experiment begins.

We need to know how many users we should include in each group.

If the sample is too small:
- We may fail to detect a real improvement.
- Our estimates may be highly uncertain.
- Our experiment may produce inconclusive results.

If the sample is unnecessarily large:
- We may spend more time and resources than needed.

## 5.1 What Determines Sample Size?

Four important inputs are:

1. **Baseline conversion rate:** The current conversion rate.
2. **Minimum Detectable Effect (MDE):** The smallest improvement we want to detect.
3. **Significance level (alpha):** Commonly 0.05.
4. **Statistical power:** Commonly 0.80.

### Minimum Detectable Effect

Suppose our current conversion rate is 10%.

We want to detect an increase to 12%.

$$\
MDE=12\%-10\%=2\ percentage\ points
\$$

The MDE should represent a business-relevant effect, not just a convenient statistical number.

### Statistical Power

Power is the probability that a test rejects the null hypothesis when a specified alternative is true.

For example:

$$\
Power=0.80
\$$

This means an 80% chance of detecting the specified effect under the assumptions used in the sample-size calculation.

It does not mean there is an 80% probability that the experiment will succeed.

## 5.2 Calculate Sample Size Using Python

We can use `statsmodels`.

Install the required libraries:

```bash
pip install pandas numpy scipy statsmodels matplotlib
```

Calculate the required sample size:

```python
from statsmodels.stats.power import NormalIndPower
from statsmodels.stats.proportion import proportion_effectsize

baseline_rate = 0.10
target_rate = 0.12

effect_size = proportion_effectsize(
    baseline_rate,
    target_rate
)

power_analysis = NormalIndPower()

required_sample = power_analysis.solve_power(
    effect_size=abs(effect_size),
    power=0.80,
    alpha=0.05,
    ratio=1,
    alternative="two-sided"
)

print("Required sample per group:", round(required_sample))
```

Expected result:

Approximately **3,835 users per group**, depending on the software version and numerical rounding.

That means:

- Group A: approximately 3,835 users.
- Group B: approximately 3,835 users.
- Total: approximately 7,670 users.

This is an approximate planning calculation. Final sample-size planning should account for the chosen statistical test, allocation, expected data loss, and experiment design.

## 5.3 What Happens When the MDE Changes?

Imagine we want to detect a smaller improvement:

- Baseline conversion: 10%.
- Target conversion: 11%.
- MDE: 1 percentage point.

A smaller effect is harder to detect.

Therefore, we need a much larger sample.

Approximate sample size:

| Baseline | Target | MDE | Approx. Sample per Group |
|---:|---:|---:|---:|
| 10% | 12% | 2 pp | 3,835 |
| 10% | 11% | 1 pp | 15,500 |

The smaller the effect we want to detect, the more users we generally need.

## 5.4 Factors That Increase Statistical Power

Power generally increases when:

- Sample size increases.
- The true effect is larger.
- Measurement variability decreases.
- The significance level increases.

Increasing alpha also increases the risk of Type I errors, so it should not be changed simply to obtain a significant result.

---

# 6. Designing a Reliable A/B Test

A good experiment requires more than running a statistical test.

Before launching an experiment, define the following:

## 6.1 Define the Business Question

Example:

"Does the redesigned checkout page increase the purchase conversion rate?"

## 6.2 Define the Primary Metric

Our primary metric is purchase conversion rate.

$$\
Conversion\ Rate=\frac{Purchases}{Unique\ Visitors}
\$$

Choose one primary metric before starting the experiment.

## 6.3 Define Guardrail Metrics

Guardrail metrics help us identify unintended negative effects.

Examples:
- Payment failure rate.
- Refund rate.
- Average order value.
- Page loading time.
- Customer support complaints.

A treatment may improve conversion while harming another important metric.

## 6.4 Randomly Assign Users

Users should be randomly assigned to A or B.

Randomization helps reduce systematic differences between groups.

## 6.5 Calculate the Sample Size

Estimate the required sample before launching the experiment.

## 6.6 Define the Experiment Duration

Consider:
- Required sample size.
- Weekly usage patterns.
- Seasonality.
- Marketing campaigns.
- External events.

Avoid stopping an experiment simply because the p-value becomes smaller than 0.05 during repeated checking. Use a pre-specified stopping rule or an appropriate sequential testing method.

## 6.7 Analyze the Results

After collecting the required data:
- Calculate conversion rates.
- Calculate absolute and relative lift.
- Calculate confidence intervals.
- Perform the hypothesis test.
- Review guardrail metrics.
- Communicate the business impact.

---

# 7. Complete A/B Testing Example

Now let's analyze a more realistic experiment.

An e-commerce company tests a redesigned checkout page.

| Metric | Group A | Group B |
|---|---:|---:|
| Visitors | 5,000 | 5,000 |
| Purchases | 500 | 600 |
| Revenue | 32,500 | 39,000 |
| Payment Failures | 150 | 140 |

Our objective is to determine whether Version B performs better.

## 7.1 Create the Dataset

```python
import pandas as pd

experiment = pd.DataFrame({
    "group": ["A", "B"],
    "visitors": [5000, 5000],
    "purchases": [500, 600],
    "revenue": [32500, 39000],
    "payment_failures": [150, 140]
})

print(experiment)
```

## 7.2 Calculate Conversion Rate

```python
experiment["conversion_rate"] = (
    experiment["purchases"] /
    experiment["visitors"]
)

print(experiment[["group", "conversion_rate"]])
```

Expected output:

| Group | Conversion Rate |
|---|---:|
| A | 10% |
| B | 12% |

## 7.3 Calculate Revenue Per Visitor

```python
experiment["revenue_per_visitor"] = (
    experiment["revenue"] /
    experiment["visitors"]
)

print(experiment[["group", "revenue_per_visitor"]])
```

Expected output:

| Group | Revenue Per Visitor |
|---|---:|
| A | 6.50 |
| B | 7.80 |

## 7.4 Calculate Average Revenue Per Purchase

```python
experiment["average_order_value"] = (
    experiment["revenue"] /
    experiment["purchases"]
)

print(experiment[["group", "average_order_value"]])
```

Expected output:

| Group | Average Revenue Per Purchase |
|---|---:|
| A | 65.00 |
| B | 65.00 |

## 7.5 Calculate Payment Failure Rate

```python
experiment["payment_failure_rate"] = (
    experiment["payment_failures"] /
    experiment["visitors"]
)

print(experiment[["group", "payment_failure_rate"]])
```

Expected output:

| Group | Payment Failure Rate |
|---|---:|
| A | 3% |
| B | 2.8% |

## 7.6 Calculate Absolute and Relative Lift

```python
rate_a = 0.10
rate_b = 0.12

absolute_lift = rate_b - rate_a

relative_lift = (
    (rate_b - rate_a) / rate_a
) * 100

print("Absolute lift:", absolute_lift)
print("Relative lift:", relative_lift)
```

Expected output:

```text
Absolute lift: 0.02
Relative lift: 20.0
```

## 7.7 Calculate the Confidence Interval for Each Group

```python
from statsmodels.stats.proportion import proportion_confint

for group, conversions, visitors in [
    ("A", 500, 5000),
    ("B", 600, 5000)
]:
    lower, upper = proportion_confint(
        count=conversions,
        nobs=visitors,
        alpha=0.05,
        method="wilson"
    )

    print(
        group,
        "Conversion rate:", conversions / visitors,
        "95% CI:", (lower, upper)
    )
```

## 7.8 Calculate the Confidence Interval for the Difference

```python
from statsmodels.stats.proportion import confint_proportions_2indep

lower, upper = confint_proportions_2indep(
    count1=600,
    nobs1=5000,
    count2=500,
    nobs2=5000,
    compare="diff",
    method="newcomb",
    alpha=0.05
)

print("Difference CI:", lower, upper)
```

The difference is B minus A.

The confidence interval is approximately +1.1 to +2.9 percentage points.

Because this interval does not include zero, it supports a positive difference at the 5% level.

## 7.9 Perform the Two-Proportion Z-Test

```python
from statsmodels.stats.proportion import proportions_ztest
import numpy as np

conversions = np.array([600, 500])
visitors = np.array([5000, 5000])

z_stat, p_value = proportions_ztest(
    count=conversions,
    nobs=visitors,
    alternative="two-sided"
)

print("Z-statistic:", z_stat)
print("P-value:", p_value)
```

Expected result, approximately:

```text
Z-statistic: 3.19
P-value: 0.0014
```

## 7.10 Interpret the Results

Our p-value is approximately 0.0014.

Since:

$$\
0.0014<0.05
\$$

We reject the null hypothesis.

**Business conclusion:**

Version B has a statistically significant higher observed conversion rate than Version A.

The conversion rate increased from 10% to 12%, representing:
- 2 percentage points of absolute lift.
- 20% relative lift.
- Higher revenue per visitor.
- The same average revenue per purchase.
- A slightly lower observed payment failure rate.

If the experiment was properly randomized and the guardrail metrics remain acceptable, the business has evidence to consider rolling out Version B.

Statistical significance alone does not guarantee that the change is commercially worthwhile. We should also consider implementation costs, long-term effects, and business impact.

---

# 8. Visualizing A/B Test Results

Visualizations make experiment results easier to understand.

## 8.1 Conversion Rate Comparison

```python
import matplotlib.pyplot as plt

groups = ["A", "B"]
conversion_rates = [0.10, 0.12]

plt.figure(figsize=(7, 5))

plt.bar(groups, conversion_rates)

plt.title("A/B Test: Conversion Rate")
plt.xlabel("Group")
plt.ylabel("Conversion Rate")

plt.ylim(0, 0.15)

plt.show()
```

## 8.2 Visualize Confidence Intervals

```python
import matplotlib.pyplot as plt

groups = ["A", "B"]

rates = [0.10, 0.12]

lower_bounds = [0.092, 0.111]
upper_bounds = [0.108, 0.129]

lower_errors = [
    rates[i] - lower_bounds[i]
    for i in range(2)
]

upper_errors = [
    upper_bounds[i] - rates[i]
    for i in range(2)
]

plt.figure(figsize=(7, 5))

plt.errorbar(
    groups,
    rates,
    yerr=[lower_errors, upper_errors],
    fmt="o",
    capsize=5
)

plt.title("Conversion Rates with 95% Confidence Intervals")
plt.ylabel("Conversion Rate")

plt.show()
```

The example bounds above are illustrative. In real analyses, use the confidence interval values calculated from your actual data.

Remember: for determining whether the groups differ, the confidence interval for the difference is more directly informative than simply looking at the overlap of individual intervals.

---

# 9. A/B Testing with Continuous Metrics

Not every experiment measures a conversion rate.

Sometimes we compare numerical metrics such as:
- Average order value.
- Revenue per user.
- Time spent on a website.
- Number of products purchased.
- Average delivery time.

For independent group means, a sample-size approximation is:

$$\
n\approx
\frac{
2(z_{1-\alpha/2}+z_{1-\beta})^2\sigma^2
}{
\Delta^2
}
\$$

Where:

- \(n\): required sample size per group.
- \(\alpha\): significance level.
- \(\beta\): Type II error probability.
- \(\sigma\): assumed standard deviation.
- \(\Delta\): minimum detectable difference.

We can use `TTestIndPower`:

```python
from statsmodels.stats.power import TTestIndPower

analysis = TTestIndPower()

required_n = analysis.solve_power(
    effect_size=0.2,
    alpha=0.05,
    power=0.80,
    ratio=1,
    alternative="two-sided"
)

print("Required sample per group:", round(required_n))
```

This is a planning method for comparing two independent means under its assumptions. The effect size is the difference divided by the assumed standard deviation.

---

# 10. Common A/B Testing Mistakes

### Mistake 1: Confusing Percentage Points with Relative Percentage

An increase from 10% to 12% is:
- 2 percentage points of absolute lift.
- 20% relative lift.

### Mistake 2: Thinking a P-value Is the Probability That H₀ Is True

A p-value is calculated under the assumption that H₀ is true. It does not give the probability that H₀ is true.

### Mistake 3: Treating Non-Significance as Proof of No Effect

If p-value is greater than 0.05, we fail to reject H₀.

We have not proved that the groups are identical.

### Mistake 4: Ignoring Sample Size

A small experiment may not have enough power to detect a meaningful improvement.

### Mistake 5: Stopping the Experiment Too Early

Repeatedly checking p-values and stopping when one becomes significant can inflate the Type I error rate.

### Mistake 6: Changing Metrics After Seeing the Results

The primary metric and analysis plan should be defined before the experiment.

### Mistake 7: Ignoring Guardrail Metrics

A higher conversion rate does not automatically mean a better customer experience.

### Mistake 8: Assuming Randomization Was Successful

Check whether the groups are comparable and whether users were assigned consistently.

### Mistake 9: Ignoring Multiple Testing

Testing many outcomes or variants increases the chance of false-positive findings. Consider an appropriate multiple-comparison correction when needed.

### Mistake 10: Confusing Statistical and Practical Significance

A tiny improvement can be statistically significant with a very large sample.

Always evaluate the business impact.

---

# 11. Exercises

Complete the exercises using Python, pandas, NumPy, and statsmodels.

## Exercise 1: Conversion Rates

An experiment produces the following results:

| Group | Visitors | Purchases |
|---|---:|---:|
| A | 2,000 | 180 |
| B | 2,000 | 220 |

Tasks:

1. Calculate the conversion rate for A.
2. Calculate the conversion rate for B.
3. Calculate the absolute lift.
4. Calculate the relative lift.
5. Explain the difference between absolute and relative lift.

## Exercise 2: Confidence Intervals

Using the data from Exercise 1:

1. Calculate a 95% Wilson confidence interval for A.
2. Calculate a 95% Wilson confidence interval for B.
3. Interpret both intervals.
4. Explain why separate confidence intervals are not the best direct test of the difference.

## Exercise 3: Two-Proportion Z-Test

Using the data from Exercise 1:

1. Define H₀ and H₁.
2. Perform a two-proportion z-test.
3. Print the z-statistic.
4. Print the p-value.
5. Interpret the result using alpha = 0.05.

## Exercise 4: Confidence Interval for the Difference

Using the same experiment:

1. Calculate the confidence interval for B minus A.
2. Determine whether the interval includes zero.
3. Explain what this tells you about the experiment.

## Exercise 5: Sample Size

A company has a baseline conversion rate of 8%.

It wants to detect an increase to 10%.

Assume:
- Alpha = 0.05.
- Power = 0.80.
- Equal group sizes.
- Two-sided test.

Tasks:

1. Calculate the effect size.
2. Calculate the required sample size per group.
3. Calculate the total sample size.
4. Explain why the company needs this many users.

## Exercise 6: Compare Minimum Detectable Effects

The company wants to detect either:
- An increase from 8% to 10%.
- An increase from 8% to 9%.

Tasks:

1. Calculate the sample size for both scenarios.
2. Compare the results.
3. Explain why the smaller effect requires more users.

## Exercise 7: Experiment Design

A company wants to test a new product page.

Describe:

1. The business question.
2. The control group.
3. The treatment group.
4. The primary metric.
5. Two guardrail metrics.
6. The null hypothesis.
7. The alternative hypothesis.
8. Why random assignment matters.
9. Why sample size must be calculated before the experiment.

## Exercise 8: Interpret a P-value

An A/B test produces:

```text
Group A conversion: 10%
Group B conversion: 10.8%
P-value: 0.08
Alpha: 0.05
```

Tasks:

1. Is the result statistically significant?
2. Should we reject H₀?
3. Does this prove that B has no effect?
4. What additional information would help us interpret the result?

---

# 12. Mini Project: E-commerce A/B Testing

## Business Scenario

An online store wants to determine whether a redesigned checkout page improves business performance.

It runs an experiment and collects the following data:

```python
import pandas as pd

experiment = pd.DataFrame({
    "group": ["A", "B"],
    "visitors": [5000, 5000],
    "purchases": [500, 600],
    "revenue": [32500, 39000],
    "payment_failures": [150, 140]
})

print(experiment)
```

## Your Tasks

### Part 1: Data Analysis

1. Calculate conversion rate.
2. Calculate revenue per visitor.
3. Calculate average revenue per purchase.
4. Calculate payment failure rate.

### Part 2: Compare the Groups

5. Calculate absolute conversion lift.
6. Calculate relative conversion lift.
7. Compare revenue per visitor.
8. Compare payment failure rates.

### Part 3: Statistical Analysis

9. Calculate Wilson confidence intervals for both conversion rates.
10. Calculate a confidence interval for the difference.
11. Perform a two-proportion z-test.
12. Interpret the p-value.
13. Decide whether the result is statistically significant.

### Part 4: Business Recommendation

Write a short report answering:

1. Did the redesigned checkout page improve conversion?
2. Is the improvement statistically significant?
3. Did revenue per visitor increase?
4. Did payment failures increase or decrease?
5. Would you recommend rolling out Version B?
6. What additional metrics would you monitor after rollout?

## Expected Deliverable

Your final report should contain:

- A summary table.
- Conversion rates.
- Absolute and relative lift.
- Confidence intervals.
- Z-test results.
- Business interpretation.
- Final recommendation.

---

# 13. Cheat Sheet

| Concept | Meaning |
|---|---|
| A/B Testing | Comparing two versions through an experiment |
| Control | Existing version |
| Treatment | New version |
| H₀ | Null hypothesis |
| H₁ | Alternative hypothesis |
| Conversion Rate | Conversions / Visitors |
| Absolute Lift | B rate - A rate |
| Relative Lift | (B rate - A rate) / A rate |
| Confidence Interval | Range of plausible parameter values |
| Alpha | Significance level |
| P-value | Probability of a result at least as extreme under H₀ |
| Statistical Power | Probability of detecting a specified effect |
| MDE | Minimum Detectable Effect |
| Type I Error | Rejecting a true H₀ |
| Type II Error | Failing to reject a false H₀ |
| Sample Size | Number of observations needed |

## Useful Python Functions

| Function | Purpose |
|---|---|
| `pd.DataFrame()` | Create a DataFrame |
| `proportion_confint()` | Confidence interval for a proportion |
| `confint_proportions_2indep()` | Confidence interval for difference in proportions |
| `proportions_ztest()` | Compare two proportions |
| `proportion_effectsize()` | Calculate proportion effect size |
| `NormalIndPower()` | Estimate sample size for proportions |
| `TTestIndPower()` | Estimate sample size for independent means |
| `plt.bar()` | Create a bar chart |
| `plt.errorbar()` | Visualize estimates and intervals |

---

# 14. Lesson Completion Checklist

Before moving to the next lesson, make sure you can:

- [ ] Explain what A/B testing is.
- [ ] Identify control and treatment groups.
- [ ] Define null and alternative hypotheses.
- [ ] Calculate conversion rates.
- [ ] Calculate absolute and relative lift.
- [ ] Explain confidence intervals.
- [ ] Calculate Wilson confidence intervals.
- [ ] Calculate a confidence interval for the difference between proportions.
- [ ] Perform a two-proportion z-test.
- [ ] Interpret p-values.
- [ ] Explain alpha and statistical power.
- [ ] Calculate sample sizes.
- [ ] Explain minimum detectable effect.
- [ ] Identify common experiment design mistakes.
- [ ] Communicate statistical results in business language.

---

# 15. What Comes Next?

**Next Lesson: SQL + Python Data Analyst End-to-End Project**

We will combine the skills from previous lessons into a practical Data Analyst project.

You will:
- Work with realistic business datasets.
- Clean data using Python and pandas.
- Query data using SQL.
- Use joins, aggregations, CTEs, and window functions.
- Perform exploratory data analysis.
- Analyze business performance.
- Create visualizations.
- Write actionable business recommendations.

The objective is to practice the complete workflow of a Data Analyst, from raw data to business insights.

---

**End of Lesson 08 — A/B Testing, Sample Size & Confidence Intervals**

Practice consistently, understand the reasoning behind each statistical method, and focus on communicating what the results mean for the business.
