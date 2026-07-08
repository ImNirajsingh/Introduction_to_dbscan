# 🌌 Clustering with DBSCAN vs. K-Means: A Comparative Analysis

An interactive Python Jupyter Notebook demonstrating the strengths of Density-Based Spatial Clustering of Applications with Noise (**DBSCAN**) compared to traditional K-Means clustering when dealing with non-linear data structures.

---

## 📌 Project Overview

Traditional clustering algorithms like K-Means often struggle with arbitrarily shaped clusters or datasets with a lot of noise. This notebook uses a synthetically generated "half-moon" dataset to visually demonstrate how DBSCAN effectively identifies contiguous regions of high data density, outperforming K-Means on non-linear shapes.

---

## 🛠️ Technology Stack & Libraries

This notebook runs on a **Python 3** environment and utilizes the following data science libraries:

* **Data Manipulation:** `pandas`
* **Data Visualization:** `matplotlib.pyplot`, `seaborn`
* **Machine Learning (Scikit-Learn):**
  * Data Generation: `make_blobs`, `make_moons`
  * Preprocessing: `StandardScaler`
  * Clustering Algorithms: `KMeans`, `DBSCAN`

---

## 🚀 Notebook Workflow

### 1. Synthetic Data Generation
* Uses Scikit-Learn's `make_moons` function to generate a 2D dataset of 500 samples structured as two interleaving half circles, with slight Gaussian noise (`noise=0.05`).
* Loads the synthetic coordinates into a Pandas DataFrame for easy handling (`Feature_1`, `Feature_2`).

### 2. Feature Scaling
* Standardizes the features using `StandardScaler` to ensure distance metrics (which DBSCAN and KMeans heavily rely on) are computed uniformly across both axes.

### 3. Applying Clustering Algorithms
* Initializes and fits the **DBSCAN** algorithm with defined hyper-parameters (e.g., `eps=0.5`, `min_samples=5`).
* Evaluates how the density-based approach maps the clusters compared to standard centroid-based approaches.

<img width="587" height="432" alt="image" src="https://github.com/user-attachments/assets/b87fc31c-83d3-4916-9544-73f3aabf00e7" />


### 4. Visualizing the Results
* Uses `seaborn.scatterplot` to map the dataset and color-code the points based on their predicted cluster labels, clearly illustrating the clustering boundaries.

<img width="587" height="432" alt="image" src="https://github.com/user-attachments/assets/5c32274e-3583-4908-846f-4a8cf30f2b56" />

---

## 💻 How to Run Locally

1. Ensure you have the required libraries installed:
   ```bash
   pip install pandas matplotlib seaborn scikit-learn jupyter





# 📉 Dimensionality Reduction using PCA

An interactive Python Jupyter Notebook focused on simplifying highly dimensional data. This project demonstrates how to use **Principal Component Analysis (PCA)** to reduce a 5-dimensional dataset down to 2 dimensions for easy visualization without losing critical variance.

---

## 📌 Project Overview

Visualizing data with more than 3 dimensions is practically impossible for the human eye. This notebook explores how PCA mathematically transforms high-dimensional features into orthogonal "Principal Components." By isolating the components that hold the most variance, we can plot complex data onto a simple 2D graph.

---

## 🛠️ Technology Stack & Libraries

This notebook runs on a **Python 3** environment and uses the following libraries:

* **Data Manipulation:** `pandas`
* **Data Visualization:** `matplotlib.pyplot`, `seaborn`
* **Machine Learning (Scikit-Learn):**
  * Data Generation: `make_blobs`
  * Preprocessing: `StandardScaler`
  * Dimensionality Reduction: `PCA`

---

## 🚀 Notebook Workflow

### 1. High-Dimensional Data Generation
* Utilizes Scikit-Learn's `make_blobs` to generate a synthetic dataset with **500 samples** and **5 distinct features** (`n_features=5`).
* The data is generated around 3 distinct centers/clusters (`centers=3`).

### 2. Standardization
* Applies a `StandardScaler` to the dataset. Since PCA is a variance-maximizing exercise, standardizing the data (mean = 0, variance = 1) is a critical prerequisite to ensure features with larger scales don't disproportionately dominate the principal components.

### 3. Principal Component Analysis (PCA)
* Initializes the PCA model and configures it to extract the top two dimensions (`n_components=2`).
* Fits and transforms the scaled 5D data, effectively compressing it into a 2-dimensional array.

### 4. 2D Visualization
* Constructs a new Pandas DataFrame containing the extracted components (`PC1` and `PC2`) alongside their true cluster labels.
* Employs `seaborn.scatterplot` to map the new 2D data, demonstrating how the original 3 clusters remain distinctly separable even after dropping 3 spatial dimensions.
* 
<img width="565" height="433" alt="image" src="https://github.com/user-attachments/assets/f6a4b0bb-1503-40a5-91a2-97b536f78569" />

---

## 💻 How to Run Locally

1. Ensure you have the necessary libraries installed:
   ```bash
   pip install pandas matplotlib seaborn scikit-learn jupyter
=======
## Niraj Singh - IIT Guwahati'28
