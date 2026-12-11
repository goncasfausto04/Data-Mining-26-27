# Lab 12 — Self-Organizing Maps (SOM)

Sources: [SOM solution](../notebooks_solutions/lab12_self_organizing_maps_sol.ipynb)

## What is a SOM?

A **2D grid of units (neurons)**. Each unit has a **weight vector with one value per feature**, so it's also a point in the data space. Training pulls the units towards the data so that the grid **represents the data**, while **neighbouring units on the grid stay similar**.

**Two spaces:**
- **Input space:** the data's dimensions. Units live here through their weights.
- **Output space:** the 2D grid you look at.

→ It **maps high-dimensional data onto a 2D grid and preserves similarity**: close on the grid = similar in the data.

## Training

For each observation:
1. Find the **BMU (Best Matching Unit)**: the unit **closest** to the observation.
2. Move the BMU **towards the observation**, and also its **grid neighbours**, less the farther they are (the **neighbourhood function**, with radius **sigma**).
3. The step size is the **learning rate**.

**Two phases:**
- **Unfolding:** large neighbourhood radius, so units spread across the data.
- **Fine-tuning:** small radius, which reduces the quantization error.

**Colour example:** 1000 random colours (R, G, B) on a 6 × 5 grid. Before training the grid is noise; **after training similar colours sit next to each other** with smooth transitions. That's topology preservation.

## Characteristics

- **Visualises high-dimensional data in 2D**, preserving similarity
- Can theoretically reach the **global optimum** (as the learning rate → 0)
- **Grid size/shape must be set beforehand**
- **Depends on the initialisation**
- **Computationally expensive**

## Quality metrics

| Metric | Measures | Good = |
|---|---|---|
| **Quantization Error (QE)** | Average distance from each point to its BMU, i.e. **how well the units represent the data** | Low |
| **Topographic Error (TE)** | Share of points whose **1st and 2nd BMUs aren't adjacent** on the grid, i.e. **topology preservation** (0–1) | Low |

In class, training reduced TE a lot (0.95 → 0.12) but QE only a little.

## Visualisations

**Component planes:** one grid per feature, coloured by that feature's weight in each unit.
- Distribution of each feature (uniform or not)
- **Outliers:** isolated extreme units
- **Correlation:** **similar patterns = positively correlated**, **inverted patterns = negatively correlated**
- Candidate segments

**U-matrix:** each unit's **average distance to its neighbours**.
- **Low values (valleys) = clusters** of similar units
- **High values (ridges) = borders** between clusters, or outliers

**Hit map:** **how many observations** have each unit as their BMU. Shows dense vs sparse areas and empty units; low-hit units may be outliers or niches.

## Two-stage clustering (SOM + k-means/HC)

1. Train a **large SOM**. An **emergent SOM** has very many units (e.g. 50 × 50), so its U-matrix shows the structure clearly.
2. **Cluster the units' weight vectors** (not the customers!) with k-means or HC.
3. **Each customer inherits the cluster of its BMU.**

**Advantages:** **efficiency** (cluster hundreds of prototypes instead of thousands of customers) and **pattern preservation** (the SOM has already smoothed the noise).

**Validate:** cluster borders should line up with the **U-matrix ridges**, and the cluster means should match the component planes.

## Check yourself

1. What is a unit's weight vector, and in which space does it live?
2. Describe one training step (BMU, neighbourhood, learning rate).
3. Unfolding vs fine-tuning?
4. QE vs TE: what does each measure?
5. How do component planes show correlation between features?
6. What do high and low values on a U-matrix mean?
7. What does a hit map show?
8. Explain two-stage clustering. Why cluster the units instead of the customers?
