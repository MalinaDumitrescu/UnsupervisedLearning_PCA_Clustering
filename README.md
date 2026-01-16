# PCA and Clustering on the Ames Housing Dataset

## Project Overview

This project explores **Principal Component Analysis (PCA)** and **clustering** techniques applied to the cleaned **Ames Housing Dataset**.
The goal is to reduce the dimensionality of the dataset while preserving most of its variance, then identify meaningful groups of houses using **k-Means clustering**.

The work focuses on:

* understanding how variance is distributed across principal components,
* evaluating different variance thresholds for dimensionality reduction,
* analyzing clustering structure and quality,
* interpreting clusters in terms of real housing characteristics.

---

## Dataset Preparation

* Dataset: **Ames Housing Dataset**
* Categorical features are properly encoded.
* Missing values are handled in advance (cleaned dataset).
* Numerical features are scaled using **Min-Max Scaling**.

In the bonus section, alternative preprocessing strategies are also explored.

---

## Principal Component Analysis (PCA)

PCA is applied to the scaled dataset to reduce dimensionality.

### Variance Analysis

* PCA is first fitted to retain **98% of the total variance**.
* For each principal component, the explained variance ratio is analyzed.
* The following questions are addressed:

  * How much variance does each principal component explain?
  * How many features remain after reducing to 98% variance?
  * How many components are needed to preserve:

    * 95% variance
    * 90% variance
    * 80% variance

### Visualizations

* A **cumulative explained variance plot** is created as a function of the number of principal components.
* This plot helps justify the selected variance thresholds.

---

## Clustering with k-Means

After dimensionality reduction, **k-Means clustering** is applied to datasets reduced at different variance levels.

### Choosing the Number of Clusters

* The **Elbow Method** is used to determine a reasonable number of clusters.
* The elbow plot shows inertia as a function of the number of clusters.
* **Silhouette plots** are generated for multiple values of *k* to assess cluster quality and separation.

### Cluster Visualization

* A **2D scatter plot** is created using the first two principal components.
* Data points are colored based on their assigned cluster.
* Visual differences between clusters are analyzed and discussed.

---

## Feature Influence on Principal Components

To interpret the principal components, **feature loadings** are computed using:

```
loadings = pca.components_.T * sqrt(pca.explained_variance_)
```

* The influence of original features on the **first two principal components** is visualized.
* These plots help explain what each principal component represents in terms of housing characteristics.

---

## Cluster Interpretation

Each cluster is analyzed and described in plain language.

Examples of questions addressed:

* What types of houses tend to appear in each cluster?
* Are clusters associated with size, quality, age, or price-related features?
* How do clusters differ from one another?

Visualizations inspired by earlier lectures (e.g. feature distributions) are used to support the interpretation.

---

## Inference on New Data

Several **synthetic but realistic houses** are manually created and used as unseen data points.

Steps:

1. New data points are scaled using the same preprocessing pipeline.
2. The data is transformed using the previously fitted PCA model.
3. The transformed points are assigned to clusters using the trained k-Means model.

The following is discussed:

* Which cluster each house is assigned to.
* Whether the assignment makes intuitive sense.
* Why PCA transformation is required before inference.

---

## Bonus Experiments

### a) Alternative Scaling and Transformations

* Results using **Min-Max Scaling** are compared with **Normalization**.
* Selected numerical features are optionally **log-transformed**.
* Differences in PCA variance distribution and clustering behavior are analyzed.
* Possible reasons for these differences are discussed.

### b) Interactive 3D Visualizations

* **Interactive 3D scatter plots** are created using the first three principal components.
* Points are colored by cluster assignment.
* Cluster centroids are plotted using a distinct symbol.
* Plots support zooming and rotation for better spatial understanding.

---

## Technologies Used

* Python
* NumPy
* Pandas
* scikit-learn
* Matplotlib / Seaborn
* (Optional) Plotly for interactive 3D visualizations

---

## Conclusion

This project demonstrates how PCA can significantly reduce dimensionality while preserving meaningful structure in the data, and how clustering can reveal distinct groups of houses with interpretable characteristics.
It also highlights the importance of preprocessing choices and careful interpretation of unsupervised learning results.