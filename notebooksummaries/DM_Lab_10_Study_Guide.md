# Lab 10 — Multi-Perspective Segmentation

Sources: [multi-perspective segmentation solution](../notebooks_solutions/lab10_multi_perspective_segmentation_sol.ipynb)

**Why perspectives?** Different stakeholders want different views. **Marketing** wants **behavioural** segments (how customers shop), **Product** wants **preference** segments (what they buy), and **Executives** want **one** unified segmentation.
→ Cluster each perspective separately, then **merge**.

## Before clustering

- **Drop recency (`rcn`):** it behaved oddly and had to be capped.
- **Remove multivariate outliers with DBSCAN** (points labelled as noise; see Lab 11).
- ⚠️ **Keep the outliers aside instead of deleting them.** At the end they are **assigned to the final segments with a classifier** (e.g. a decision tree).

## Step 1: define the perspectives

- **Behavioural / demographic:** income, frequency, % online, spent online
- **Preference / product:** clothes, kitchen, small appliances, toys, housekeeping

This needs **domain knowledge and critical thinking**: there's no automatic rule.

## Step 2: choose the algorithm and k for each perspective

Compare **R² vs k** for k-means and HC (each linkage).
- **k-means had the highest R² at every k**; **single linkage ≈ 0** (it chains everything into one big cluster).
- Final choice: behavioural **k = 4**, product **k = 3**.

## Step 3: cross the perspectives

4 × 3 = **12 combinations**. They're **unbalanced** (from ~50 to ~1500 customers) and **too many to act on**. → **Merge them.**

## Step 4: merge with HC on the centroids (key technique)

1. Compute the **centroid** (mean feature values) of each of the 12 combinations.
2. Run **hierarchical clustering (ward) on those 12 centroids** and look at the dendrogram.
3. Cut it to get the final number of segments (here **7**).
4. Each customer gets the final label of their combination.

**Why it works:** HC is far too slow on thousands of customers but trivial on 12 centroids. You get **k-means' speed + HC's dendrogram** to decide how many segments to keep.

Result: 7 segments, **R² ≈ 0.59**.

## Step 5: profiling

- **Metric features:** heatmap / parallel coordinates of the segment means, **plus segment sizes**.
- **Categorical features:** **normalised stacked bars** (proportion of each category per segment).
- Then turn each segment into a **business persona**.

## Feature importance through R²

For each feature: **what share of its variance is explained by the segments?**
$$R^2_j = 1 - \frac{SS_{w,j}}{SS_{t,j}}$$
Here **clothes (0.74)** and **frequency/spending (~0.7)** separate the segments most; product categories like toys/housekeeping (~0.47) separate them least.

Alternative: train a **decision tree** on the segment labels. It gives feature importances **and** can classify the outliers you set aside.

## Check yourself

1. Why segment by perspective instead of using all features at once?
2. Why keep the DBSCAN outliers aside, and what do you do with them at the end?
3. Why did single linkage give R² ≈ 0?
4. Why not stop at the 12 combinations?
5. Explain the HC-on-centroids merge. Why centroids and not all customers?
6. How is per-feature R² computed, and what does it tell you?
