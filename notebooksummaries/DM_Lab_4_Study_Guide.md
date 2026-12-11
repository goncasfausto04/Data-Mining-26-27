# Lab 4 — Data Visualization I (Numeric Features)

Sources: [data visualization solution](../notebooks_solutions/lab04_data_visualization_sol.ipynb)

**Goal:** understand distributions, relationships and outliers before **segmentation**.

## Univariate: one variable at a time

### Histogram

Shows the **shape** of the distribution.
⚠️ **The number of bins changes the story:** with too few bins a **bimodal** distribution (two peaks) can look like a single hump. Try several.

### Box plot

- Box = **Q1 to Q3**; line = **median**
- **IQR = Q3 − Q1**
- Whiskers stop at the last value inside **[Q1 − 1.5·IQR, Q3 + 1.5·IQR]**
- Points beyond them = **potential univariate outliers**

## Good visualisation practice

- **Remove chart-junk, maximise data-ink:** only ink that carries information
- Adapt style and font size to where the plot will be shown (paper, slides, poster)

## Bivariate: pairs of numeric variables

| Plot | Use |
|---|---|
| **Scatter** | Raw relationship. With many points, use transparency so overlap is visible |
| **Hexbin** | **Dense data:** counts per hexagon instead of thousands of overlapping dots |
| **2D KDE** | Smooth density contours |
| **Joint plot** | Bivariate plot + **marginal** distributions on the sides |
| **Pair plot** | All pairs at once; the diagonal shows each variable's distribution |

They show **positive / negative / no relationship** and **bivariate outliers**: points that look normal on each variable alone but unusual in combination.

## Correlation matrix

Pearson correlation between all metric features, shown as a heatmap. A good one:
- Fixed scale **−1 to 1, centred at 0**, with a **diverging** colour map (one colour per sign)
- **Annotations only for strong values** (e.g. |r| ≥ 0.5)
- **Lower triangle only** (the matrix is symmetric)

Findings: birth year vs income ≈ −0.93 (older → richer); **frq vs mnt ≈ 0.98**, so they're nearly the **same information** (redundant).

## ⚠️ Correlation ≠ relationship

Birth year vs small_appliances has **r ≈ 0**, but the plot shows a **clear non-linear pattern**. **Pearson only captures linear relationships.** Always look at the plot.

## Check yourself

1. How can the number of bins mislead you?
2. How are box plot whiskers and outliers defined?
3. When is a hexbin better than a scatter plot?
4. What's a bivariate outlier?
5. Why a diverging colour map, centred at 0, lower triangle only?
6. Two features with r = 0.98: what does that mean for clustering?
7. Can two variables be related with r ≈ 0? How?
