# Lab 6 — Data Preprocessing I (Missing Values, Outliers, Features)

Sources: [data preprocess solution](../notebooks_solutions/lab06_data_preprocess_sol.ipynb)

## Types of missing values

| Type | Missingness depends on… | Example |
|---|---|---|
| **MCAR**: Completely At Random | **nothing** | A software glitch didn't save some fields |
| **MAR**: At Random | **other observed** variables | Younger customers leave income blank more often |
| **MNAR**: Not At Random | **the missing value itself** | Low-income customers hide their income |

The type matters: it decides **which imputation is reasonable**.

## Imputation

### Central tendency (univariate)

- **Numeric → median** (or mean). **Categorical → mode.**
- **Mean or median?** On **skewed** data, or data with outliers, the mean is pulled towards the tail, so **the median is more robust**. Imputing the mean adds a spike where few real values are.
- Simple, but it **ignores the relationships** between variables.

### KNN imputer (multivariate)

Fill the gap with the **average of the k most similar observations**, where similarity is measured on the other features.

**Example** (k = 2, Manhattan), B's missing F2:

| | F1 | F2 |
|---|---|---|
| A | 2 | 10 |
| B | 4 | ? |
| C | 6 | 30 |
| D | 7 | 40 |

Distances on F1: A = 2, C = 2, D = 3 → neighbours A and C → **(10 + 30) / 2 = 20**.

⚠️ It **only works with numeric variables**. In the project, decide **case by case**.

## Outliers

### IQR method

Remove a row if **any** feature is outside [Q1 − 1.5·IQR, Q3 + 1.5·IQR].
⚠️ Here it kept only **~82% of the data**: far too aggressive. On skewed variables it removes many valid customers.

> **Rule of thumb: don't remove more than ~5% of the data.** (Only a rule of thumb.)

### Manual thresholds

Set limits per feature from the box plots; strange categorical values can be filtered too. It's **subjective but controlled**: ~96% kept.

### Combining methods

Remove a row only if **both** methods flag it. More robust.

### Winsorizing (capping)

Instead of deleting, **cap extreme values** at a threshold (e.g. recency above 100 → 100). You **keep the customer** and reduce the extreme value's influence.

## Feature engineering

Create **new features** from the existing ones; you can always drop them later. Examples: real **age** from year of birth, **money spent online** = total spent × % online.

## Feature selection

**Redundancy:** **highly correlated features carry the same information**, and in clustering they'd **count twice** in the distance. Keep one per group (we dropped `age`, `birth_year`, `mnt`).
→ **Keep the dropped ones in the dataset: they're still useful for profiling the clusters.**

**Relevancy:** is the feature useful for the task? A feature that correlates with nothing is often irrelevant too.

**Preprocessing is iterative:** after each step, explore again.

## Check yourself

1. Define MCAR, MAR and MNAR with an example of each.
2. Why prefer the median for skewed variables?
3. How does the KNN imputer work? Compute the example.
4. Why was the IQR method too aggressive here?
5. What's winsorizing, and why do it instead of deleting?
6. Why is redundancy a problem for clustering in particular?
7. Why keep redundant features in the dataset after removing them from clustering?
