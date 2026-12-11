# Labs 1–2 — Introduction and Distances

Sources: [distances solution](../notebooks_solutions/lab01_distances.ipynb) · [Lab 1 slides](../presentations/DM_lab1.pdf) · [Lab 2 slides](../presentations/DM_lab2.pdf)

## What is data mining?

**Discovering interesting patterns and knowledge from large amounts of data.** In this course it's mostly **unsupervised**: there's no target to predict. We look for structure: groups (clustering), similar items, unusual cases (anomalies).

### Knowledge discovery process (KDD)

1. **Data cleaning:** remove noise and inconsistent data
2. **Data integration:** combine multiple sources
3. **Data selection:** keep only the relevant data
4. **Data transformation:** aggregate/consolidate into a form you can mine
5. **Data mining:** apply methods to extract patterns
6. **Pattern evaluation:** which patterns are actually interesting?
7. **Knowledge presentation:** visualise and communicate

Real-world uses: **customer segmentation**, recommendation systems, anomaly detection.

## The project (ACDC)

**Customer segmentation** for a coworking company, following **CRISP-DM**. Combine three perspectives:
- **Value-based:** how much each customer is worth
- **Behavioural:** usage habits, attendance
- **Demographic:** age and other attributes

## Distances: the core idea

Unsupervised methods need a way to say how **similar** two observations are. A distance does that: **small distance = similar, large = different.**

**Euclidean (L2):** the straight line (Pythagoras in n dimensions)
$$d(P,Q) = \sqrt{\sum (p_i - q_i)^2}$$

**Manhattan (L1):** the city-block path (sum of absolute differences)
$$d(P,Q) = \sum |p_i - q_i|$$

Euclidean squares the differences, so **one large difference weighs more** than in Manhattan.

### ⚠️ The scale problem

People A (170 cm, 30 years) and B (185 cm, 25 years): the height difference (15) outweighs the age difference (5) **just because of the units**. **Features with bigger ranges dominate the distance**, and that's why we **scale** the data before clustering (Lab 7).

## Distance matrix

A square matrix with the distance between **every pair** of observations:
- **Diagonal = 0** (each point vs itself)
- **Symmetric:** d(i, j) = d(j, i)
- n observations → n × n matrix, so it grows fast with large datasets

**Nearest neighbour** = the smallest value in a row, **excluding the diagonal**.

This matrix is the starting point of **hierarchical clustering** (Lab 8).

## Check yourself

1. List the 7 steps of the knowledge discovery process.
2. Euclidean vs Manhattan: formulas, and which one penalises large differences more?
3. Why does a feature's scale affect the distance? What's the fix?
4. Why is the diagonal of a distance matrix zero, and why is the matrix symmetric?
5. How do you find a point's nearest neighbour from the matrix?
