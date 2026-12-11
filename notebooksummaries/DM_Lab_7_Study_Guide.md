# Lab 7 — Data Preprocessing II (Scaling and Encoding)

Sources: [data preprocess solution](../notebooks_solutions/lab07_data_preprocess_sol.ipynb)

## Why scale?

Distance-based methods add up differences across features. **Income is in the tens of thousands while kitchen items go from 0 to 40, so income would dominate every distance.** Scaling puts the features on comparable ranges.

## MinMax scaling → [0, 1]

$$x' = \frac{x - \min}{\max - \min}$$

Ages 11 to 26: 14 → (14 − 11) / 15 = **0.2**, 26 → **1**, 11 → **0**.
⚠️ **Very sensitive to outliers:** one extreme value becomes the max and squeezes everything else near 0.

## Standard (z-score) scaling → mean 0, std 1

$$z = \frac{x - \mu}{\sigma}$$

**z = how many standard deviations from the mean.** With μ = 40 and σ = 10, the values 30, 40, 50 → **−1, 0, 1**.
Unbounded, and less distorted by a single outlier. **This is the one we kept.**

## ⚠️ Scaling doesn't change the shape

Histograms and box plots look **identical** after scaling; only the axis numbers change. Scaling **doesn't fix skewness or outliers**.

## Fit vs transform

- **Fit** = learn the parameters (min/max, or mean/std).
- **Transform** = apply them.
- With a train/test split, **fit only on the training data** and transform both. Fitting on test data **leaks information**. This holds for any preprocessing step (imputers, encoders…).

## One-hot encoding

Algorithms need numbers. **One-hot encoding** turns each category into its own **0/1 column**.
- Fix strange categories first (e.g. "Whatever" → the mode).
- **Drop one category per variable:** it can be inferred (all zeros = the dropped one), so keeping it adds a redundant column.
- ⚠️ Binary one-hot columns **don't behave like continuous variables** in a distance. We **cluster on the metric features** and use the categorical ones to **profile** the clusters.

## Check yourself

1. Why do features need to be scaled before clustering?
2. MinMax-scale 22 when min = 11 and max = 26.
3. With μ = 40, σ = 10, what's the z-score of 25?
4. Which scaler is more sensitive to outliers, and why?
5. Does scaling change a distribution's shape?
6. Where do you fit a scaler when there's a train/test split, and why?
7. Why drop one category in one-hot encoding?
