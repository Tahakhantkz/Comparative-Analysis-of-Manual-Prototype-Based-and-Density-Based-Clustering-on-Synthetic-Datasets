# Manual Prototype-Based Clustering vs DBSCAN

## Project Overview

This project explores two different clustering approaches: a manually implemented prototype-based clustering method and DBSCAN (Density-Based Spatial Clustering of Applications with Noise).

The aim was to implement both methods from scratch and compare how they behave on synthetic datasets with different structures. Rather than relying on ready-made clustering algorithms, the core clustering logic, distance calculations and evaluation methods were developed manually using NumPy.

The experiments helped demonstrate why some clustering algorithms work well with compact, well-separated groups, while others are better suited to irregular shapes and datasets containing noise.

This assignment was completed as part of the **Applied Machine Learning** module for the MSc in Data Science and Analytics.

## Datasets

Two synthetic datasets were created to compare the clustering algorithms under different conditions.

### Dataset A – Gaussian Clusters

This dataset consists of three Gaussian clusters generated using multivariate normal distributions with identity covariance matrices.

- Three distinct clusters
- 40 points in each cluster
- Approximately spherical cluster shapes
- Relatively well-separated groups

This dataset was used to evaluate how effectively prototype-based clustering could locate and adjust centroids towards compact groups of points.

### Dataset B – Ring, Blob and Noise

The second dataset was designed to be more challenging and contains a combination of:

- A noisy ring-shaped structure
- A Gaussian blob
- Uniformly distributed noise

This creates a dataset with non-convex structure and different density patterns, making it useful for testing the limitations of centroid-based methods and the flexibility of density-based clustering.

## Methods Implemented

### 1. Manual Prototype-Based Clustering

I implemented an online centroid adjustment method where centroids are updated immediately after a data point is assigned, rather than waiting until the end of an iteration.

The implementation includes:

- Deterministic centroid initialisation
- Selecting initial points based on spatial diversity
- Euclidean distance calculations
- Nearest-centroid assignment
- Manual incremental centroid updates
- Tracking Sum of Squared Errors (SSE) across epochs
- Visualising centroid movement and clustering results

The centroid update rule uses a learning rate to gradually move each centroid towards assigned data points.

### 2. Learning Rate Comparison

I tested different learning rates to investigate their effect on convergence speed and stability.

The values tested were:

- 0.01
- 0.05
- 0.2

The comparison focuses on how quickly the SSE decreases, whether the centroids stabilise, and how larger learning rates can cause fluctuations or overshooting.

### 3. DBSCAN – Implemented From Scratch

DBSCAN was also implemented manually using Euclidean distances and a pairwise distance matrix.

The implementation includes:

- Pairwise distance calculations
- Neighbourhood searches
- Core-point identification
- Cluster expansion
- Noise identification
- Epsilon selection using the k-nearest-neighbour distance curve

The parameters were selected based on the generated datasets:

- **Dataset A:** ε = 1.2
- **Dataset B:** ε = 1.4
- **Minimum neighbours:** 4

This allowed the algorithm to identify dense regions and separate points that could not be assigned to a cluster.

## Evaluation

The clustering results were assessed using both visual analysis and quantitative metrics.

### Sum of Squared Errors (SSE)

SSE was used to track the performance of the prototype-based clustering method across epochs and to observe how centroid positions changed during training.

### Silhouette Score

I manually implemented the silhouette score to assess how well the points were grouped based on within-cluster cohesion and separation from neighbouring clusters.

The score was used to compare clustering quality across the datasets.

## Key Findings

- **Dataset A** was well suited to prototype-based clustering because of its compact and clearly separated Gaussian groups.
- The prototype-based method achieved a silhouette score of 0.78 on Dataset A, compared with 0.43 on Dataset B.
- Centroid-based clustering struggled to represent the ring-shaped structure in Dataset B.
- DBSCAN was theoretically more suitable for Dataset B because of its ability to identify non-convex clusters and noise.
- DBSCAN's performance depended heavily on the selection of ε and the minimum number of neighbours.
- A learning rate of 0.2 reduced SSE quickly at the beginning but resulted in unstable fluctuations.
- A learning rate of 0.01 was slower but more stable.
- A moderate learning rate of 0.05 provided a reasonable balance between convergence speed and stability.

The experiments showed that the suitability of a clustering algorithm depends heavily on the underlying structure of the data, rather than relying solely on numerical evaluation metrics.

## Technologies Used

- Python
- NumPy
- Matplotlib

All core clustering logic and evaluation calculations were implemented manually, without using pre-built clustering algorithms.



## Author

**Taha Khan**  
MSc in Data Science and Analytics  
Applied Machine Learning  


---

This project provided practical experience in understanding clustering behaviour, implementing algorithms from scratch, visualising optimisation processes and evaluating how different methods respond to varying data structures.
