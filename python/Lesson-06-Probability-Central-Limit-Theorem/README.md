# Lesson 06: Python - Probability & the Central Limit Theorem

## Learning Objectives

In this lesson, you will learn how to work with probability, understand random events, explore probability distributions, and apply the Central Limit Theorem (CLT) using Python.

These concepts are essential because they help answer questions such as:

- What is the probability that a customer will purchase a product?
- How likely is an order to be returned?
- Are two events independent?
- What is the probability of purchasing given that a customer received a marketing email?
- How can we simulate random events?
- Why do sample means tend to follow a normal distribution?
- How does sample size affect the reliability of an estimate?

By the end of this lesson, you should be able to calculate probabilities, simulate random experiments, understand common probability distributions, and explain how the CLT supports statistical analysis.

---

# 1. Probability Fundamentals

## 1.1 What Is Probability?

Probability measures how likely an event is to happen.

Its value ranges from 0 to 1:

| Probability | Meaning |
|---:|---|
| 0 | Impossible |
| 0.25 | 25% chance |
| 0.50 | 50% chance |
| 0.75 | 75% chance |
| 1 | Certain |

The basic probability formula is:

$$
\
P(A)=\frac{\text{Favourable outcomes}}{\text{Total equally likely outcomes}}
\
$$

For example, when rolling a fair six-sided die:

- Probability of rolling a 3: $$\(1/6\)$$
- Probability of rolling an even number: $$\(3/6=0.5\)$$
- Probability of rolling a number greater than 4: $$\(2/6\)$$

**Important:** This formula assumes all possible outcomes are equally likely.

## 1.2 Calculate Probability with Python

Imagine an online store has 100 orders:

- 60 Delivered
- 25 Returned
- 15 Cancelled

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

orders = pd.DataFrame({
    "order_id": range(1, 101),
    "status": (
        ["Delivered"] * 60 +
        ["Returned"] * 25 +
        ["Cancelled"] * 15
    )
})

total_orders = len(orders)

delivered = (orders["status"] == "Delivered").sum()

probability_delivered = delivered / total_orders

print(probability_delivered)
```

Expected result:

```text
0.6
```

The observed proportion of delivered orders is 60%.

This is called **empirical probability** because it is calculated using observed data.

## 1.3 Complement Rule

The complement of an event is the event not happening.

$$\
P(A^c)=1-P(A)
\$$

Example:

If the probability that an order is delivered is 0.60, the probability that it is not delivered is:

```python
p_delivered = 0.60

p_not_delivered = 1 - p_delivered

print(p_not_delivered)
```

Expected result:

```text
0.4
```

---

# 2. Addition and Multiplication Rules

## 2.1 Addition Rule: A or B

The probability of event A or event B occurring is:

$$\
P(A\cup B)=P(A)+P(B)-P(A\cap B)
\$$

We subtract the overlap so that it is not counted twice.

For mutually exclusive events, which cannot happen at the same time:

$$\
P(A\cup B)=P(A)+P(B)
\$$

Example:

When rolling one fair die, the events "roll a 1" and "roll a 6" are mutually exclusive.

## 2.2 Multiplication Rule: A and B

For independent events:

$$\
P(A\cap B)=P(A)\times P(B)
\$$

Example:

The probability of getting heads twice when tossing a fair coin twice:

$$\
0.5\times0.5=0.25
\$$

```python
p_heads = 0.5

p_two_heads = p_heads * p_heads

print(p_two_heads)
```

Expected result:

```text
0.25
```

For dependent events, use conditional probability:

$$\
P(A\cap B)=P(A)\times P(B|A)
\$$

---

# 3. Independent and Dependent Events

## 3.1 Independent Events

Two events are independent if the occurrence of one does not change the probability of the other.

Example:

- A customer visits a website.
- A separate fair coin toss results in heads.

The coin toss does not depend on the website visit.

## 3.2 Dependent Events

Two events are dependent if knowing that one occurred changes the probability of the other.

Example:

A box contains:

- 3 red products
- 2 blue products

Two products are selected without replacement.

The probability of selecting a red product first is:

$$\
P(R_1)=\frac{3}{5}
\$$

If the first product was red, only 2 red products remain out of 4:

$$\
P(R_2|R_1)=\frac{2}{4}
\$$

Therefore:

$$\
P(R_1\cap R_2)=\frac{3}{5}\times\frac{2}{4}=0.30
\$$

The second probability changes because the first product was not replaced.

---

# 4. Conditional Probability

## 4.1 What Is Conditional Probability?

Conditional probability measures the probability of an event happening given that another event has already happened.

Formula:

$$\
P(A|B)=\frac{P(A\cap B)}{P(B)}
\$$

Provided that $$\(P(B)>0\)$$.

Business example:

Imagine an online store has 200 customers:

| | Purchased | Did not purchase | Total |
|---|---:|---:|---:|
| Received email | 50 | 50 | 100 |
| Did not receive email | 20 | 80 | 100 |
| Total | 70 | 130 | 200 |

Questions:

- What is the probability that a customer purchased?
- What is the probability that a customer purchased given they received an email?
- What is the probability that a customer received an email given they purchased?

```python
p_purchase = 70 / 200

p_purchase_given_email = 50 / 100

p_email_given_purchase = 50 / 70

print(p_purchase)
print(p_purchase_given_email)
print(p_email_given_purchase)
```

Expected results:

```text
0.35
0.5
0.7142857142857143
```

Notice that:

$$\
P(Purchase|Email)\neq P(Email|Purchase)
\$$

The condition matters. These probabilities answer different questions.

## 4.2 Conditional Probability Using Pandas

```python
customers = pd.DataFrame({
    "customer_id": range(1, 201),
    "received_email": (
        ["Yes"] * 100 + ["No"] * 100
    ),
    "purchased": (
        ["Yes"] * 50 +
        ["No"] * 50 +
        ["Yes"] * 20 +
        ["No"] * 80
    )
})

print(pd.crosstab(
    customers["received_email"],
    customers["purchased"]
))
```

Calculate purchase rate by email group:

```python
purchase_rate = customers.groupby(
    "received_email"
)["purchased"].apply(
    lambda x: (x == "Yes").mean()
)

print(purchase_rate)
```

Expected results:

- Email group: 50%
- No-email group: 20%

This is useful for analyzing campaign performance.

**Important:** An observed association does not prove that the email caused the purchases. Other factors may influence the result.

---

# 5. Random Variables and Probability Distributions

## 5.1 What Is a Random Variable?

A random variable assigns a numerical value to the outcome of a random process.

Example: randomly select one customer and record whether they make a purchase.

- X = 1: customer purchases.
- X = 0: customer does not purchase.

This is a discrete random variable because it can take specific, countable values.

Two important types:

| Type | Meaning | Example |
|---|---|---|
| Discrete | Countable values | Number of orders, number of purchases |
| Continuous | Any value within a range | Delivery time, customer spending, height |

## 5.2 Discrete Probability Distributions

A probability distribution describes the possible values of a random variable and their probabilities.

For a fair six-sided die:

| Outcome | Probability |
|---:|---:|
| 1 | 1/6 |
| 2 | 1/6 |
| 3 | 1/6 |
| 4 | 1/6 |
| 5 | 1/6 |
| 6 | 1/6 |

All probabilities must add up to 1.

```python
outcomes = np.array([1, 2, 3, 4, 5, 6])
probabilities = np.array([1/6] * 6)

print(probabilities.sum())
```

Expected result:

```text
1.0
```

Simulate 10,000 die rolls:

```python
rolls = np.random.choice(
    outcomes,
    size=10000,
    p=probabilities
)

print(
    pd.Series(rolls)
    .value_counts(normalize=True)
    .sort_index()
)
```

The observed proportions should be approximately 1/6 for each outcome. They will not necessarily be exactly equal.

## 5.3 Bernoulli Distribution

A Bernoulli random variable represents one experiment with two possible outcomes:

- Success: 1
- Failure: 0

Example: whether a customer purchases a product.

## 5.4 Binomial Distribution

A binomial random variable counts the number of successes across a fixed number of independent Bernoulli trials, each with the same probability of success.

Example:

- 10 customers visit a website.
- Each independently has a 20% probability of purchasing.
- How many customers will purchase?

```python
n = 10
p = 0.20

purchases = np.random.binomial(
    n=n,
    p=p,
    size=10000
)

print("Average purchases:", purchases.mean())
```

The expected number of purchases is:

\[
E(X)=n\times p=10\times0.20=2
\]

The simulated average should be close to 2.

Visualize the simulated results:

```python
plt.figure(figsize=(8, 5))

plt.hist(
    purchases,
    bins=np.arange(-0.5, 11.5, 1),
    edgecolor="black"
)

plt.title("Simulated Number of Purchases")
plt.xlabel("Number of Purchases")
plt.ylabel("Frequency")

plt.show()
```

This is useful for understanding conversion counts, successful transactions, and other yes/no business outcomes.

## 5.5 Normal Distribution

The normal distribution is a continuous, symmetrical, bell-shaped probability distribution.

Its main characteristics:

- It is symmetrical around its mean.
- Mean, median, and mode are equal.
- The total area under the curve equals 1.
- The standard deviation determines how spread out the curve is.

### The Empirical Rule

For an approximately normal distribution:

| Range | Approximate proportion |
|---|---:|
| Within 1 standard deviation of the mean | 68% |
| Within 2 standard deviations of the mean | 95% |
| Within 3 standard deviations of the mean | 99.7% |

For example, if delivery times are normally distributed with:

- Mean = 30 minutes
- Standard deviation = 5 minutes

Approximately 68% of delivery times fall between 25 and 35 minutes.

**Important:** The empirical rule applies to approximately normal distributions. Do not automatically apply it to every business dataset.

## 5.6 Generate Normally Distributed Data with NumPy

```python
delivery_times = np.random.normal(
    loc=30,
    scale=5,
    size=10000
)

print("Mean:", delivery_times.mean())
print("Standard deviation:", delivery_times.std())

plt.figure(figsize=(8, 5))

plt.hist(delivery_times, bins=30)

plt.title("Distribution of Delivery Times")
plt.xlabel("Delivery Time (minutes)")
plt.ylabel("Frequency")

plt.show()
```

Here:

- `loc` represents the population mean.
- `scale` represents the population standard deviation.
- `size` represents the number of observations generated.

---

# 6. The Central Limit Theorem (CLT)

## 6.1 What Is the Central Limit Theorem?

The Central Limit Theorem is one of the most important concepts in statistics.

In simple terms:

**If we repeatedly take sufficiently large independent random samples from a population with a finite variance, the distribution of the sample means will become approximately normal, even if the original population is not normally distributed.**

This is true under the appropriate sampling conditions.

There are three different things you must distinguish:

1. **Population distribution:** The distribution of all individual observations.
2. **Sample distribution:** The individual observations in one particular sample.
3. **Sampling distribution of the mean:** The distribution of means from many repeated samples.

The CLT describes the third one.

## 6.2 Why Is the CLT Important?

Imagine you work for an online retailer with 100,000 customers.

You want to estimate the average amount customers spend per order.

Analyzing every order may be unnecessary or impractical.

Instead, you can:

1. Randomly select a sample of orders.
2. Calculate the average order amount.
3. Repeat this process many times.
4. Observe the distribution of those sample averages.

The CLT explains why the distribution of sample means tends to become approximately normal as the sample size increases, under its assumptions.

This is a foundation for:

- Confidence intervals
- Hypothesis testing
- Estimating population means
- A/B testing
- Statistical inference

## 6.3 The Mathematical Foundation

If the population has:

- Mean $$\(\mu\)$$
- Standard deviation $$\(\sigma\)$$

Then the sampling distribution of the sample mean has:

**Expected mean:**

$$\
E(\bar{X})=\mu
\$$

**Standard error:**

$$\
SE_{\bar{X}}=\frac{\sigma}{\sqrt{n}}
\$$

Where $$\(n\)$$ is the sample size.

In practice, the population standard deviation is often unknown, so we estimate the standard error using the sample standard deviation:

$$\
SE_{\bar{X}}\approx\frac{s}{\sqrt{n}}
\$$

The two important results are:

- The center of the sampling distribution is the population mean.
- Its spread decreases as the sample size increases.

## 6.4 The CLT Does Not Mean the Population Becomes Normal

This is a very common misunderstanding.

Suppose customer spending is strongly right-skewed because a small number of customers spend much more than everyone else.

Taking a larger sample does not transform the original customer spending distribution into a normal distribution.

Instead, it is the distribution of repeated sample means that becomes approximately normal.

This distinction is essential.

## 6.5 Simulate the Central Limit Theorem with Python

Let's create a strongly right-skewed population.

We will use an exponential distribution to represent customer spending.

```python
np.random.seed(42)

population = np.random.exponential(
    scale=100,
    size=100000
)

print("Population mean:", population.mean())
print("Population standard deviation:", population.std())
```

Visualize the population:

```python
plt.figure(figsize=(8, 5))

plt.hist(population, bins=50)

plt.title("Original Population: Customer Spending")
plt.xlabel("Spending")
plt.ylabel("Frequency")

plt.show()
```

You should see a right-skewed distribution.

Now take repeated samples and calculate their means:

```python
sample_means = []

sample_size = 30
number_of_samples = 1000

for _ in range(number_of_samples):

    sample = np.random.choice(
        population,
        size=sample_size,
        replace=False
    )

    sample_means.append(sample.mean())

sample_means = np.array(sample_means)
```

Visualize the sampling distribution:

```python
plt.figure(figsize=(8, 5))

plt.hist(sample_means, bins=30)

plt.title("Sampling Distribution of the Mean")
plt.xlabel("Sample Mean")
plt.ylabel("Frequency")

plt.show()
```

Compare the two distributions:

- The original population is right-skewed.
- The distribution of sample means is much more symmetrical and approximately normal.

## 6.6 What Happens When Sample Size Increases?

Let's compare sample sizes of 5, 30, and 100.

```python
np.random.seed(42)

sample_sizes = [5, 30, 100]
number_of_samples = 1000

fig, axes = plt.subplots(1, 3, figsize=(15, 4))

for ax, n in zip(axes, sample_sizes):

    means = []

    for _ in range(number_of_samples):

        sample = np.random.choice(
            population,
            size=n,
            replace=False
        )

        means.append(sample.mean())

    ax.hist(means, bins=30)
    ax.set_title(f"Sample Size = {n}")
    ax.set_xlabel("Sample Mean")
    ax.set_ylabel("Frequency")

plt.tight_layout()
plt.show()
```

Observe:

- With a sample size of 5, sample means may still be noticeably skewed.
- With a sample size of 30, the distribution is usually more symmetrical.
- With a sample size of 100, it is typically more concentrated and approximately normal.

The exact behavior depends on the population distribution and sampling conditions. There is no universal rule that a sample size of 30 always guarantees normality.

## 6.7 How Sample Size Affects Standard Error

Remember:

$$\
SE=\frac{\sigma}{\sqrt{n}}
\$$

Let's calculate the theoretical standard error for our exponential population.

```python
population_std = population.std()

for n in [5, 10, 30, 50, 100, 500]:

    se = population_std / np.sqrt(n)

    print(f"Sample size: {n}, SE: {se:.2f}")
```

As sample size increases, standard error decreases.

This means the sample means become more concentrated around the population mean.

**Key distinction:**

- Standard deviation describes the spread of individual observations.
- Standard error describes the spread of sample means.

The CLT connects these two ideas.

---

# 7. Common Mistakes

### Mistake 1: Confusing probability with certainty

A 70% probability does not guarantee that an event will happen.

### Mistake 2: Confusing independent and mutually exclusive events

Independent events do not affect each other's probabilities. Mutually exclusive events cannot happen together.

### Mistake 3: Reversing conditional probability

\(P(A|B)\) is not generally equal to \(P(B|A)\).

### Mistake 4: Assuming correlation proves causation

A relationship between two variables does not automatically mean one caused the other.

### Mistake 5: Thinking the CLT makes the population normal

It describes the sampling distribution of sample means.

### Mistake 6: Assuming sample size 30 always works

The required sample size depends on the population distribution and sampling conditions.

### Mistake 7: Confusing standard deviation and standard error

- Standard deviation measures variation among individual observations.
- Standard error measures sampling variability of a statistic.

### Mistake 8: Ignoring sampling bias

A large biased sample can still produce misleading conclusions.

---

# 8. Practice Exercises

Use Python and NumPy for the exercises. Show your code and explain your results.

## Exercise 1 — Basic Probability

An online store has 500 orders:

- 350 Delivered
- 100 Returned
- 50 Cancelled

Calculate the probability of:

1. An order being delivered.
2. An order being returned.
3. An order being cancelled.
4. An order not being delivered.

## Exercise 2 — Complement Rule

The probability that a customer completes a purchase is 0.35.

Calculate the probability that the customer does not purchase.

## Exercise 3 — Addition Rule

A customer can purchase either Product A or Product B.

Given:

- $$\(P(A)=0.40\)$$
- $$\(P(B)=0.30\)$$
- $$\(P(A\cap B)=0.10\)$$

Calculate the probability that a customer purchases Product A or Product B.

## Exercise 4 — Independent Events

A website visitor has a 20% probability of purchasing.

Assume two visitors make independent purchase decisions.

Calculate the probability that both purchase.

## Exercise 5 — Dependent Events

A box contains 5 red products and 3 blue products.

Two products are selected without replacement.

Calculate the probability that both selected products are red.

## Exercise 6 — Email Campaign

Use this table:

| | Purchased | Did not purchase |
|---|---:|---:|
| Received email | 80 | 120 |
| Did not receive email | 40 | 160 |

Calculate:

1. $$\(P(Purchase)\)$$
2. $$\(P(Purchase|Email)\)$$
3. $$\(P(Email|Purchase)\)$$
4. $$\(P(Purchase|No\ Email)\)$$

Explain the difference between questions 2 and 3.

## Exercise 7 — Pandas Probability

Create a DataFrame with 1,000 customers.

Generate a column called `purchased` with Yes/No values using NumPy.

Calculate the observed purchase rate.

Hint: Try `np.random.choice()`.

## Exercise 8 — Dice Simulation

Simulate 10,000 rolls of a fair six-sided die.

Calculate the observed probability of:

1. Rolling a 1.
2. Rolling an even number.
3. Rolling a number greater than 4.

Compare the results with the theoretical probabilities.

## Exercise 9 — Binomial Distribution

A customer has a 30% probability of purchasing.

Simulate 20 independent customers across 10,000 experiments.

Calculate:

1. The average number of purchases per experiment.
2. The theoretical expected number of purchases.
3. The distribution of purchase counts.

## Exercise 10 — Normal Distribution

Generate 10,000 observations from a normal distribution with:

- Mean = 100
- Standard deviation = 15

Calculate the mean and standard deviation of the generated data.

Create a histogram.

Approximately what percentage of observations fall within one standard deviation of the mean?

## Exercise 11 — Understand the CLT

In your own words, explain:

1. What the Central Limit Theorem states.
2. What a sampling distribution is.
3. Why sample means become approximately normally distributed.
4. Why the original population does not have to be normal.

## Exercise 12 — Simulate Sample Means

Create a right-skewed population using:

```python
population = np.random.exponential(
    scale=100,
    size=100000
)
```

Take 1,000 samples, each containing 30 observations.

Calculate and store the mean of every sample.

Create a histogram of the sample means.

Describe its shape.

## Exercise 13 — Compare Sample Sizes

Repeat Exercise 12 using sample sizes:

- 5
- 30
- 100

Create three histograms and compare their shapes.

Which sampling distribution appears most symmetrical?

## Exercise 14 — Standard Error

Using the population from Exercise 12, calculate the theoretical standard error for sample sizes:

- 10
- 25
- 50
- 100
- 500

Explain the relationship between sample size and standard error.

## Exercise 15 — Business Interpretation

A company wants to estimate average customer spending.

The population is strongly right-skewed.

Explain why taking repeated samples and analyzing their means can be useful.

Discuss how the CLT helps, and identify at least two assumptions or limitations.

---

# 9. Mini Project — Customer Purchase Probability & CLT

## Scenario

You work as a Junior Data Analyst for an e-commerce company.

The marketing team wants to understand customer purchasing behavior and estimate average customer spending.

You have to simulate a customer dataset and prepare a statistical analysis.

## Part 1 — Generate Customer Data

Create 10,000 customers with:

- `customer_id`
- `age`
- `received_email`
- `purchased`
- `order_amount`

Use reasonable simulated values.

You can generate purchase outcomes using `np.random.choice()` and spending values using a suitable probability distribution.

## Part 2 — Analyze Purchase Probability

Calculate:

- Overall purchase probability
- Purchase probability among customers who received an email
- Purchase probability among customers who did not receive an email
- Probability of receiving an email given that a customer purchased

Present the results in a Pandas summary table.

## Part 3 — Analyze Customer Spending

For customers who purchased, calculate:

- Mean spending
- Median spending
- Standard deviation
- Minimum and maximum
- 25th and 75th percentiles

Create a histogram of spending.

Explain whether the distribution is symmetrical or skewed.

## Part 4 — Apply the Central Limit Theorem

Take 1,000 random samples of 30 purchasing customers.

Calculate the mean spending for every sample.

Create a histogram of the sampling distribution.

Repeat the process with sample sizes of 5 and 100.

Compare the distributions.

## Part 5 — Calculate Standard Error

Calculate the standard error for each sample size.

Explain why the standard error changes.

## Part 6 — Write a Business Report

Answer these questions:

1. What percentage of customers purchased?
2. Did customers who received emails have a different observed purchase rate?
3. What is the average customer spending?
4. Is the spending distribution skewed?
5. What happens to the sampling distribution as sample size increases?
6. Why is the CLT useful for estimating average customer spending?

### Expected Deliverables

- Python notebook or script
- Customer dataset
- Probability summary table
- Descriptive statistics
- Histograms
- Sampling distribution comparison
- Standard error calculations
- Short business report

---

# 10. Quick Cheat Sheet

| Concept | Formula / Python |
|---|---|
| Basic probability | `favourable / total` |
| Complement | `1 - P(A)` |
| Addition rule | `P(A) + P(B) - P(A and B)` |
| Independent events | `P(A) * P(B)` |
| Conditional probability | `P(A and B) / P(B)` |
| Expected binomial value | `n * p` |
| Normal simulation | `np.random.normal(mean, std, size)` |
| Binomial simulation | `np.random.binomial(n, p, size)` |
| Random sampling | `np.random.choice(data, size=n)` |
| Sample mean | `np.mean(sample)` |
| Standard error | `s / np.sqrt(n)` |
| Exponential simulation | `np.random.exponential(scale, size)` |

### Important Formulas

**Basic probability**

\[
P(A)=\frac{\text{Favourable outcomes}}{\text{Total equally likely outcomes}}
\]

**Complement rule**

\[
P(A^c)=1-P(A)
\]

**Addition rule**

\[
P(A\cup B)=P(A)+P(B)-P(A\cap B)
\]

**Independent events**

\[
P(A\cap B)=P(A)\times P(B)
\]

**Conditional probability**

\[
P(A|B)=\frac{P(A\cap B)}{P(B)}
\]

**Expected value of a binomial random variable**

\[
E(X)=n\times p
\]

**Standard Error of the Mean**

\[
SE=\frac{\sigma}{\sqrt{n}}
\]

When population standard deviation is unknown:

\[
SE\approx\frac{s}{\sqrt{n}}
\]

---

# 11. Lesson Completion Checklist

Before moving to the next lesson, make sure you can:

- [ ] Explain what probability means.
- [ ] Calculate basic and complementary probabilities.
- [ ] Understand the addition rule.
- [ ] Distinguish independent and dependent events.
- [ ] Understand conditional probability.
- [ ] Calculate empirical probabilities using Pandas.
- [ ] Understand discrete and continuous random variables.
- [ ] Understand Bernoulli and binomial distributions.
- [ ] Simulate random events using NumPy.
- [ ] Understand the normal distribution.
- [ ] Explain the Central Limit Theorem.
- [ ] Distinguish a population distribution from a sampling distribution.
- [ ] Simulate repeated samples and calculate their means.
- [ ] Explain how sample size affects standard error.
- [ ] Connect the CLT to real Data Analyst work.

---

# 12. What You Should Know as a Data Analyst

Probability and the Central Limit Theorem are not just mathematical concepts.

They help you understand uncertainty and make better decisions using data.

A good Data Analyst should not simply report:

> 60% of customers purchased a product.

A better analyst asks:

- How was this probability calculated?
- How many customers were included?
- Is the sample representative?
- Are the events independent?
- Does receiving an email relate to a higher purchase rate?
- Could other factors explain the difference?
- How reliable is the estimated average spending?
- How does sample size affect our conclusions?

The goal is not only to calculate probabilities.

**The goal is to understand uncertainty, evaluate evidence, and communicate reliable business insights.**

---

# 13. What Comes Next?

In Lesson 07, we will build on probability and sampling distributions by learning:

**Statistical Inference: Confidence Intervals & Hypothesis Testing**

Topics will include:

- Null and alternative hypotheses
- Significance levels
- P-values
- Type I and Type II errors
- One-sample and two-sample tests
- Practical A/B testing examples

