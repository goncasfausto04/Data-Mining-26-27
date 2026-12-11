# Lab 3 — Data Exploration

Sources: [data exploration solution](../notebooks_solutions/lab03_data_exploration_sol.ipynb)

## The data

A relational database of ~9000 retail customers. Key features:
- **RFM-style:** **frq** (frequency: number of purchases), **rcn** (recency: days since last purchase), **mnt** (monetary: € spent)
- **Product counts:** clothes, kitchen, small_appliances, toys, house_keeping
- `per_net_purchase` (% online), income, and categoricals: education, marital status, gender, dependents, satisfaction (`description`)

⚠️ **Always compare the data with the metadata.** `age` actually stores the **year of birth**. Read it as an age and every conclusion is wrong (e.g. a negative correlation with income actually means *older* customers earn more).

## First look: what to check

- **Size** (rows × columns)
- **Data types:** do they match what the variable means?
- **Descriptive statistics:** numeric → mean, median, std, min/max, quartiles. Categorical → count, unique values, mode (top), frequency.
- **Unique values** of categoricals, which is where strange values show up

## Data quality problems found

1. **Hidden missing values.** No NaNs at first, but some fields held an **empty string**. Missing data doesn't always look missing.
2. **Wrong data types.** Income was read as text (because of the empty strings), and `dependents` is binary but was stored as text.
3. **Duplicates.** None here, but always check.
4. **Strange values.** An education level called "OldSchool", and a marital status called "Whatever".

## Does the operation make sense?

The software will happily **sum a whole row** or **add frq + mnt**, but these mix different units and **mean nothing**. Just because you can compute it doesn't mean it's meaningful.

## Metric vs non-metric features

**Split them first:** they get different statistics (mean vs mode), different plots, and different treatment in preprocessing and clustering.

## Univariate visual exploration

- **Histogram:** the shape of a distribution (skew, peaks)
- **Box plot:** median, quartiles and **potential outliers**

## Preprocessing roadmap

- **Coherence check:** inconsistent values, missing values, outliers
- **Data editing:** fix inconsistent values
- **Data cleansing:** remove outliers / bad rows / useless features
- **Data wrangling:** feature engineering and transformation
- **Data reduction:** fewer dimensions or rows, summaries

## Check yourself

1. Why must you compare the data with the metadata? Give the example from class.
2. Name four data-quality problems to look for.
3. How can missing values be "hidden"?
4. Give an operation that runs without error but makes no sense.
5. Why separate metric and non-metric features?
6. What are the five preprocessing steps?
