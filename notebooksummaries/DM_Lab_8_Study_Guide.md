# Lab 8 — Hierarchical Clustering

Sources: [hierarchical clustering notebook](../notebooks/lab08_hierarchical_clustering.ipynb)

From here on we cluster the **preprocessed data** (imputed, outliers removed, scaled) on the **metric features**. Categorical/one-hot features are kept for **profiling**.

## Agglomerative clustering (bottom-up)

1. Start with **each point as its own cluster** (k = N).
2. Compute the distances between all clusters (**the distance matrix**).
3. **Merge the two closest** clusters.
4. Update the distance matrix.
5. Repeat until **everything is one cluster** (k = 1).

The result is a **dendrogram** (a tree of merges). **k isn't chosen in advance**; you cut the tree afterwards.

## Linkage: the distance between two clusters

| Linkage | Distance = |
|---|---|
| **Single** | the **closest** pair of points (min). Tends to make long "chains" |
| **Complete** | the **farthest** pair of points (max) |
| **Average** | the **average** over all pairs |
| **Ward** | merge the pair that **increases the within-cluster variance (SSw) the least**. Same objective as k-means |

## Characteristics

- **Bottom-up** (agglomerative)
- **Greedy/local:** takes the best merge now and never revisits it
- **No reallocation:** once merged, a point can't change cluster
- **Deterministic:** same result every run
- **Doesn't scale:** needs the full N × N distance matrix

## Evaluation: sums of squares and R²

- **SSt** (total): sum of squared distances of all points to the **global centroid**
- **SSw** (within): sum of squared distances of each point to **its cluster centroid**. How **compact** the clusters are.
- **SSb** (between): sum over clusters of **n_k × squared distance of the cluster centroid to the global centroid**. How **separated** the clusters are.

$$SS_t = SS_w + SS_b \qquad R^2 = \frac{SS_b}{SS_t}$$

**R² = share of the total variance explained by the clustering** (0 to 1).
⚠️ **R² always increases with k** (k = N → R² = 1), so look for the **elbow**, where an extra cluster stops adding much.

Use R² to compare **linkage methods** and **numbers of clusters**. **Ward** usually scores highest (it minimises SSw directly); **single** scores very low (chaining).

## Dendrogram

- The **height** of each merge = the distance between the merged clusters.
- **Choosing k:** find the **first big jump** in height. A long vertical line means two quite different groups got merged. Cut below it; the number of lines you cross = k.

**k = 4 vs k = 5:** going from 4 to 5 **splits exactly one** of the 4 clusters (the solutions are nested). Ask whether that split means something for the business.

## Profiling

- **Heatmap of cluster means** per feature (standardised data, so 0 = average), with a diverging colour map.
- **Compare with the population mean:** is each cluster above or below average?
- **Always show cluster sizes:** a "valuable" cluster of 30 customers is not the same as one of 3000.
- Finish by **naming each cluster** and proposing a **marketing strategy**.

## Check yourself

1. Describe the agglomerative algorithm. How does it use the distance matrix?
2. Single vs complete vs average vs ward?
3. Classify HC: bottom-up/top-down, greedy/global, deterministic/stochastic, reallocation?
4. Define SSt, SSw and SSb. How are they related?
5. What does R² measure? Why not just pick the k with the highest R²?
6. How do you choose k from a dendrogram?
7. Why show cluster sizes when profiling?
