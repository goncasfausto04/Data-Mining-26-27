# Lab 11 — Density-Based Clustering (Mean Shift, DBSCAN) and GMM

Sources: [density clustering solution](../notebooks_solutions/lab11_density_clustering_sol.ipynb)

## Why go beyond k-means?

- **Spherical assumption:** can't find irregular shapes
- **Forced assignment:** every point must join a cluster, so edge cases get averaged away
- **Outlier sensitivity:** extreme values pull the centroids

⚠️ **Outliers aren't always errors.** In customer data they're often **high-value or special-attention customers**: noise is a **business insight**.

---

## Mean Shift

Each seed repeatedly **moves to the mean of the points inside its window (bandwidth)**, climbing towards the **densest area** (a mode). Seeds that end at the same mode form one cluster.

- **No need to set k.**
- Clusters of **any shape**; **robust to outliers**.
- Depends on the **bandwidth**: **too small → many micro-clusters; too large → everything merges.** It can be **estimated** from the average distance to the nearest neighbours.
- **Main drawback: poor scalability.**

Result here: 4 clusters, one of them huge (7418 of 8817), R² ≈ 0.21.
There's **no "correct" number of clusters**: it's a trade-off between **detail** and **manageable campaigns**.

---

## DBSCAN

Two parameters: **ε (eps)**, the neighbourhood radius, and **MinPts**, the minimum number of neighbours.

| Point | Definition |
|---|---|
| **Core** | Has ≥ MinPts points within ε |
| **Border** | Within ε of a core point, but not core itself |
| **Noise** | Neither → **outlier** |

Clusters = core points connected through their ε-neighbourhoods, plus their border points.

- **No need to set k.**
- **Any shape and size.**
- **Detects outliers explicitly.**
- **Very sensitive to ε**, which is hard to tune.
- ⚠️ **Fails when clusters have different densities** (one ε can't fit all of them).

**Choosing the parameters:**
- **MinPts ≈ 2 × number of dimensions** (more for large/noisy data).
- **ε from the k-distance graph:** each point's distance to its k-th nearest neighbour, sorted. Choose ε at the **elbow**. Points in clusters have close neighbours; noise points don't.

**Result:** **1 cluster + 793 noise points**, R² ≈ 0.07. The data is one dense cloud with no density gaps.
→ Here DBSCAN is useful as a **multivariate outlier detector** (which is how Lab 10 uses it), and the **noise customers can be profiled**.

---

## Gaussian Mixture Models (GMM)

Assumes the data is a **mixture of k Gaussian distributions**, with parameters estimated by **EM (Expectation-Maximization)**.

- **Soft clustering:** each point gets a **probability of belonging to each cluster**.
- Handles **elliptical** clusters (k-means only round ones).
- **k must be set beforehand.**
- **Covariance type** = how flexible each cluster's shape is: **spherical** (round) → **diagonal** (axis-aligned ellipses) → **full** (any ellipse). **Tied** = all clusters share one shape. More flexibility → more complex shapes, more cost.

**Choosing k: AIC / BIC, lower is better.** **BIC penalises complexity more**, so it prefers simpler models.

Result: 3 balanced clusters, **R² ≈ 0.36** (the best of the three methods here).
**Using the probabilities:** ~4.6% of customers had a top probability **below 0.7**. They're **uncertain, between segments**, so don't spend targeted-campaign budget on them.

---

## Which method when?

| Need | Method |
|---|---|
| Find and profile outliers / VIPs / misfits | **DBSCAN** |
| Natural density modes, no k, small data | **Mean Shift** |
| **Confidence** per assignment, elliptical clusters | **GMM** |
| Fast, round, similar-sized clusters | k-means |

## Check yourself

1. Three k-means limitations that density methods address?
2. How does Mean Shift work? What does the bandwidth do?
3. Define core, border and noise points.
4. How do you choose MinPts and ε?
5. Why did DBSCAN find a single cluster? What is it still good for?
6. When does DBSCAN fail?
7. What's "soft" about GMM? What does the covariance type control?
8. AIC vs BIC: which prefers simpler models?
9. How would you use GMM probabilities in marketing?
