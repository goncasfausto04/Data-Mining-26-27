# Lab 5 — Data Visualization II (Categorical Features + EDA Mistakes)

Sources: [data visualization solution](../notebooks_solutions/lab05_data_visualization_sol.ipynb) · [EDA common mistakes](../eda_common_mistakes.pdf)

## Univariate categorical

**Bar chart of counts**, with the bars **sorted by frequency**. One colour is enough: **colour must carry meaning**.
Look for **rare categories** (e.g. "OldSchool": 26 customers) and **high cardinality** (too many categories).

## Two categorical variables

**Contingency table** (crosstab): counts for every combination → **stacked bar chart**.

### ⚠️ Absolute vs relative counts (important)

There are many more men than women, so in **absolute** counts every male bar is bigger, which looks like a difference. **Normalised (each bar = 100%)**, the satisfaction mix is about the same for both genders: **no relationship**.
→ **To compare groups of different sizes, use proportions.** A decision-maker reading raw counts would be misled.

## Categorical vs numeric

| Variables | Plot |
|---|---|
| 1 numeric + 1 categorical | Histogram / box plot **per category** |
| 2 numeric + 1 categorical | Scatter / KDE **coloured by category** |

Example: splitting `toys` by `dependents` shows that **customers with dependents buy more toys**, which you can't see in the overall histogram.

## Correlation measures by data type

| Pair | Measure |
|---|---|
| numeric–numeric (linear) | **Pearson** |
| numeric–numeric (monotonic/rank) | **Spearman** |
| numeric–categorical | **Phi-k** (0–1) |
| categorical–categorical | **Cramér's V** (0–1) |

Automatic profiling reports are a **helpful first look**, but they **don't replace your own analysis**.

## EDA common mistakes (project feedback)

**Missing values**
- Show the **% missing per variable**; don't hunt for them by hand.
- Say whether they're **MCAR / MAR / MNAR** and **justify it with statistics**: it decides the imputation method.

**Colour**
- Use colour **only when it means something**; too many colours make it unreadable.
- **Density plots:** show only the density, with a **light → dark** colour map.
- **One consistent colour map** across notebook, slides and report.

**A good correlation matrix has:**
1. The **right correlation method** for the data
2. **Lower triangle only**
3. A **diverging** colour map
4. Annotations only where needed
5. **No boolean variables** (with exceptions)
6. **An interpretation**

**Distributions**
- Don't hide outliers in box plots without checking them first.
- **KDE estimates a continuous function: don't use it on discrete data.**

**Other**
- Avoid pie charts (use bars).
- Don't plot indices.
- Go deeper on **duplicates**.
- Think about **which data types should go into clustering**.
- **Always interpret**, for clustering *and* for the business. "r = 0.6" alone isn't an insight.

## Check yourself

1. Why can absolute stacked bars be misleading? What fixes it?
2. Is gender related to satisfaction here? How do you know?
3. Which plot would you use for 2 numeric + 1 categorical variable?
4. Which correlation measure fits each pair of data types?
5. List the six features of a good correlation matrix.
6. Why shouldn't you use a KDE on discrete data?
