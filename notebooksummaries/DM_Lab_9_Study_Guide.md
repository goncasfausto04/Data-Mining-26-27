# Lab 9 — K-Means Clustering

Sources: [k-means solution](../notebooks_solutions/lab09_kmeans_clustering_sol.ipynb)

## How k-means works

1. Choose **k** and place k initial **centroids**.
2. **Assign** each point to its nearest centroid.
3. **Move** each centroid to the mean of its points.
4. Repeat 2–3 until the assignments stop changing (convergence).

It minimises **inertia = SSw**: the sum of squared distances of each point to its centroid. That's the same SSw as in Lab 8, and the same goal as Ward linkage.

## Characteristics

- **k must be set beforehand.**
- One of the **fastest** clustering algorithms.
- **Stochastic:** results **depend on the initial centroids**.
- Can get stuck in **local optima**.
- Favours **convex (round)** and **isotropic (same size/shape)** clusters.
- **Reallocates:** points can switch cluster at every iteration (unlike HC).
- **Every point must belong to a cluster**, and outliers pull the centroids.

## Better initialisation

- **k-means++:** spreads the initial centroids **far apart**, which usually gives better solutions than random starts.
- **Multiple runs (n_init):** run several times with different starts and **keep the one with the lowest inertia**. This fights local optima.

## Choosing k

### Inertia (elbow) plot

Inertia **always decreases** as k grows, so look for the **elbow** where the improvement flattens.

### Silhouette coefficient

For each point:
$$s = \frac{b - a}{\max(a, b)}$$
- **a** = mean distance to the points in **its own** cluster
- **b** = mean distance to the points in the **nearest other** cluster

| s | Meaning |
|---|---|
| ≈ +1 (b > a) | Well matched, far from the neighbouring clusters |
| ≈ 0 (a = b) | On the **boundary** between two clusters |
| < 0 (b < a) | Probably in the **wrong cluster** |

- The average silhouette scores the whole solution; **higher is better**. Not defined for k = 1.
- Here the best was **k = 3 (≈ 0.24)**. Low values overall mean **no strongly separated clusters**.

## Comparing with HC

A crosstab of k-means vs HC labels shows partial overlap. **Different algorithms give different partitions, even with the same k.**

## Clustering by perspectives (preview of Lab 10)

Instead of clustering all features together, split them into **business perspectives** (e.g. behaviour: income, frequency, online; preference: product categories), cluster each one separately, then **cross the results**. ⚠️ Validate k for each perspective.

## Profiling plots

- **Heatmap** of cluster means
- **Parallel coordinates:** one line per cluster across the features, with a reference line at 0 (the average). Easy to see where clusters differ.

## Check yourself

1. Describe the k-means steps. What does it minimise?
2. Why is k-means stochastic? How do k-means++ and multiple runs help?
3. Which cluster shapes does k-means handle badly?
4. Define a and b in the silhouette. What do s = 1, 0 and −1 mean?
5. Inertia vs silhouette: why use both to choose k?
6. Why can k-means and HC with the same k give different clusters?
