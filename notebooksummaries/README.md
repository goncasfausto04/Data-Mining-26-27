# Data Mining — Lab Study Guides

| Lab | Topic |
|---|---|
| [1–2](DM_Lab_1-2_Study_Guide.md) | Introduction, environment setup, distances |
| [3](DM_Lab_3_Study_Guide.md) | Data exploration |
| [4](DM_Lab_4_Study_Guide.md) | Visualization I: numeric features, correlation |
| [5](DM_Lab_5_Study_Guide.md) | Visualization II: categorical features, EDA common mistakes |
| [6](DM_Lab_6_Study_Guide.md) | Preprocessing I: missing values, outliers, feature engineering/selection |
| [7](DM_Lab_7_Study_Guide.md) | Preprocessing II: scaling, one-hot encoding |
| [8](DM_Lab_8_Study_Guide.md) | Hierarchical clustering, SS / R² |
| [9](DM_Lab_9_Study_Guide.md) | K-means, inertia, silhouette |
| [10](DM_Lab_10_Study_Guide.md) | Multi-perspective segmentation, merging with HC on centroids |
| [11](DM_Lab_11_Study_Guide.md) | Mean Shift, DBSCAN, GMM |
| [12](DM_Lab_12_Study_Guide.md) | Self-Organizing Maps |
| [13](DM_Lab_13_Study_Guide.md) | Cluster visualization: PCA, t-SNE, UMAP |

## The pipeline in one view

**Explore** (3–5) → **Clean** (6: impute, outliers, new features, drop redundant) → **Scale + encode** (7) → **Cluster** (8 HC · 9 k-means · 11 density/GMM · 12 SOM) → **Combine perspectives** (10) → **Evaluate** (R², silhouette, QE/TE) → **Visualise + profile** (13) → **Business personas**
