# Lab 13 — Cluster Visualization (PCA, t-SNE, UMAP)

Sources: [cluster visualization notebook](../notebooks/lab13_cluster_visualization.ipynb) · class notes

We take the **7 final segments** from Lab 10. **The problem:** they live in **9 dimensions**, and you can't plot 9D. So we **reduce to 2D only to visualise** and validate the clusters. The clustering itself was done in the full space.

> ⚠️ **PCA, t-SNE and UMAP are not clustering algorithms.** They don't create groups. k-means, HC, DBSCAN etc. **make** the clusters; PCA / t-SNE / UMAP only **project the data to 2D so we can see** whether those clusters look separated. (SOM is the exception: it gives a 2D map *and* can be used to cluster.)
>
> Workflow: **cluster in the full space → reduce to 2D → colour the points by cluster → check and explain.**

---

## PCA (Principal Component Analysis)

Creates new axes, the **principal components**:
- each one is a **linear combination** of the original features
- they're **orthogonal** (uncorrelated)
- they're **ordered by the variance they explain** (PC1 explains the most)

**Characteristics:** linear · preserves **global** structure · **interpretable** · **deterministic**.

**How much is lost in 2D?** Look at the **cumulative explained variance**. Whatever PC1 + PC2 don't explain is the information the plot loses. It's a trade-off: **simplicity vs information loss**.

⚠️ **Overlap in a 2D PCA plot doesn't necessarily mean bad clusters.** They may be separated in dimensions the plot doesn't show.

### Loadings vs correlations (focus of the class)

| | **Loadings** | **Correlations** |
|---|---|---|
| What | The **weights** in PC = l₁·f₁ + l₂·f₂ + … | Pearson r between each **feature** and the **PC scores** |
| Range | Unbounded | **[−1, 1]** |
| Tells you | **How the PC is built** | **How strongly** each feature is related to the PC |
| | | correlation = loading × √(eigenvalue) **on standardised data** (our case); easier to explain |

(Careful with the names: some software already calls "eigenvector × √eigenvalue" the *loadings*. In our notebook, loadings = the raw weights.)

**Tip from class: start with the correlations, then go back to the real values.** The correlations tell you which features drive each component. Then check the actual feature values (cluster means) to see **how much** each feature really differs.

**Name the components** from the loadings/correlations. Here: **PC1 ≈ "rich, in-store"**, **PC2 ≈ "poor, online"**.

**Reading the clusters on the PCA plot (shown in class):**
1. Plot the customers on PC1 × PC2, **coloured by cluster**, and mark each **cluster's centre**.
2. Make a heatmap of the **cluster means**, adding the mean PC1 and PC2 scores as extra rows.
3. Describe each cluster by its position (e.g. Cluster 3 = low PC1, average PC2 → *not* a rich in-store shopper) and turn that into a **marketing strategy**.

**The professor's view:** PCA is interpretable *in theory*, but **in practice the components are hard to interpret**, and **he doesn't like it much**. What it's good at: the **best global view**, i.e. how the whole dataset looks **zoomed out**.

---

## t-SNE (t-Distributed Stochastic Neighbor Embedding)

Turns distances into **neighbour probabilities** in the original space and in 2D, then makes the two match (minimising the **KL divergence**). **Neighbours stay neighbours.**

**It only cares about neighbours: it keeps the neighbours right, not the distances.**
- **Close in the plot → usually really close in the original data**, especially within the same visible group (the professor's point).
- ⚠️ Not guaranteed: two different groups can be placed **side by side**, so points on their touching edges look close without being similar. Low perplexity can also create **fake clumps** from noise.
- **Far apart → not neighbours**, but **how far** (and how big each group looks) **means nothing**.

→ **Best for details** (zoomed in), bad for the big picture.

- **Perplexity** ≈ the number of neighbours each point looks at (default 30). **Changing it changes what gets separated:** low → many small, fragmented groups (very local); higher → bigger groups and a better overall picture.
- **Stochastic:** different runs give different layouts. Starting from a **PCA initialisation** makes it more stable and better at the global structure.

---

## UMAP (Uniform Manifold Approximation and Projection)

**The idea only (the maths is graph theory, and the professor said we don't need it):**
1. Each point **extends a radius** around itself; points whose **radii overlap get connected**. The result is a **weighted graph**: the closer the points, the stronger the link.
2. The radius **adapts to each point**, based on the distance to its n-th nearest neighbour, so dense and sparse areas are both handled.
3. Then UMAP finds a **2D layout whose graph looks as similar as possible** to that one.

**The mammoth example** (from the [Understanding UMAP](https://pair-code.github.io/understanding-umap/) page the professor recommended): a **3D mammoth skeleton** projected to 2D.
- **UMAP** keeps the body parts together, so you can still recognise the mammoth: **global structure preserved**.
- **t-SNE** at normal perplexity **spreads the pieces out** and the overall shape is lost. It needs a huge perplexity (~1000) to start showing it, and that's very slow.
- **Takeaway: what matters is reading the visualisations**, not the maths.

- Preserves **local and global** structure: **"the best of both worlds"**, and **the professor's favourite**.
- **Much faster** and **more stable** than t-SNE (the course's claim, compared with t-SNE from a random start). Example from the article: 70,000 points with 784 features took **under 3 minutes with UMAP vs 45 with scikit-learn's t-SNE**.
  - Research nuance: much of UMAP's global-structure advantage comes from its **non-random (spectral) start**. t-SNE started from PCA does about as well, and modern t-SNE implementations are about as fast.
- **Can place new data** on an existing map.
- **n_neighbors** (the main parameter, local ↔ global): **more neighbours → better overall structure, but fine detail is lost**. Very low → the global picture is almost gone, and **fake clusters** can appear.
- **min_dist** (how tightly points pack): 0 → tight clumps (fine detail); high → spread out (broad picture).

⚠️ **Same reading rules as t-SNE:** **cluster sizes mean nothing**, and **distances between clusters probably mean nothing** either, even though cluster *positions* are better kept than in t-SNE.

---

## Comparison

| | PCA | t-SNE | UMAP |
|---|---|---|---|
| Interpretability | **High** | Low | Medium |
| Stability | **Perfect** | Low | High |
| Global structure | **Excellent** | Poor | Good |
| Local structure | Poor | **Excellent** | Good |
| Speed | Fast | **Slow** | Fast |
| New data | Easy | Must recompute | Can transform |

**In one line:** **PCA = zoomed out (global)** · **t-SNE = zoomed in (details/neighbours)** · **UMAP = both**.

- **Use more than one method:** consistent patterns across methods give you confidence and stop you over-interpreting a single plot.
- **Colour the maps by feature** (income, frequency…), not just by cluster, to see **which features drive each region**.
- **Match the method to the audience:** PCA for executives (explainable), t-SNE for local detail, UMAP for a balanced, reproducible view.

## Check yourself

1. Why do we need dimensionality reduction to visualise clusters? Are PCA/t-SNE/UMAP clustering methods?
2. What are principal components, and how are they ordered?
3. How do you measure what's lost in a 2D PCA plot?
4. Does overlap in 2D PCA mean the clustering is bad?
5. Loadings vs correlations: what does each tell you? Why start with correlations?
6. What does perplexity control? Can you compare cluster distances or sizes in t-SNE?
7. What do n_neighbors and min_dist control in UMAP?
8. Which method would you show an executive, and why?
