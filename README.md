# Self-Optimal Clustering (SOC)

> A novel clustering algorithm that optimizes cluster quality using **Lagrange Interpolation** and the **Global Silhouette Index (GSI)** for adaptive threshold selection.

![MATLAB](https://img.shields.io/badge/MATLAB-R2021+-orange)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Status](https://img.shields.io/badge/Project-Completed-success)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview

Self-Optimal Clustering (SOC) is an advanced clustering algorithm proposed as an improvement over Mountain Clustering (MMC) and Improved Mountain Clustering (IMC).

Unlike traditional mountain-based methods that rely on heuristic threshold selection, SOC automatically optimizes the clustering threshold using **Lagrange Interpolation** to maximize the **Global Silhouette Index (GSI)**, resulting in higher-quality clustering and improved image segmentation.

This project was developed as part of the **EE656: Artificial Intelligence, Machine Learning, Deep Learning and its Applications** course at **Indian Institute of Technology Kanpur (IIT Kanpur)**.

---

## ✨ Features

- Adaptive threshold optimization
- Automatic cluster center selection
- Iterative threshold refinement
- Image segmentation using SOC
- Comparison with multiple clustering algorithms
- Mathematical proof of convergence
- Performance evaluation using standard clustering metrics

---

## 🧠 Algorithms Compared

- K-Means
- Mountain Clustering (MMC)
- Improved Mountain Clustering (IMC)
- IMC-1
- IMC-2
- Modified Mountain Clustering
- Fuzzy C-Means (FCM)
- **Self-Optimal Clustering (SOC)**

---

## 📊 Validation Metrics

The following cluster validation indices are used for evaluation:

- Global Silhouette Index (GSI)
- Partition Index (PI)
- Separation Index (SI)
- Dunn Index (DI)

Higher values of:

- ✅ GSI
- ✅ Dunn Index

Lower values of:

- ✅ Partition Index
- ✅ Separation Index

indicate better clustering performance.

---

## 🚀 SOC Workflow

1. Normalize the input data.
2. Compute the initial threshold.
3. Calculate mountain potentials.
4. Select cluster centers.
5. Assign nearby points.
6. Remove clustered points.
7. Repeat until all clusters are formed.
8. Compute GSI.
9. Fit a Lagrange interpolation polynomial.
10. Obtain the optimal threshold.
11. Update threshold scaling factor.
12. Repeat until convergence.

---

## 📂 Project Structure

```
.
├── soc/
│   ├── run_soc.m
│   ├── MATLAB source files
│   └── output folders
│
├── other_clustering.ipynb
├── images/
├── results/
├── report.pdf
└── README.md
```

---

## 🖼 Image Segmentation

SOC has been applied to RGB image segmentation.

The algorithm:

- Extracts RGB features
- Performs adaptive clustering
- Optimizes thresholds iteratively
- Produces segmented output images with improved cluster quality

---

## 📈 Experimental Results

Across multiple image segmentation datasets, SOC consistently achieved superior clustering quality.

### Example Performance (4 Clusters)

| Algorithm | GSI |
|------------|------|
| K-Means | 0.4625 |
| Mountain | 0.4710 |
| IMC | 0.4544 |
| FCM | 0.4544 |
| **SOC** | **0.7148** |

### Example Performance (5 Clusters)

| Algorithm | GSI |
|------------|------|
| K-Means | 0.3965 |
| Mountain | 0.3842 |
| IMC | 0.4262 |
| FCM | 0.3906 |
| **SOC** | **0.6780** |

SOC achieved the highest Global Silhouette Index while maintaining competitive Partition, Separation, and Dunn indices.

---

## 🛠 Technologies Used

- MATLAB
- Python
- Jupyter Notebook
- Machine Learning and Statistics Toolbox
- Image Processing

---

## ▶️ Running the Project

### MATLAB Implementation

1. Open MATLAB.
2. Navigate to the `soc` folder.

```matlab
run_soc
```

3. Enter:

- Image filename
- Number of clusters

The program will generate segmented images and clustering statistics.

---

### Jupyter Notebook

Open

```
other_clustering.ipynb
```

Run all cells after specifying:

- Image path
- Number of clusters

---

## 📌 Applications

- Image Segmentation
- Computer Vision
- Medical Imaging
- Pattern Recognition
- Remote Sensing
- Unsupervised Learning

---

## 📚 Mathematical Highlights

The project includes:

- Threshold optimization using Lagrange interpolation
- Convergence analysis
- Silhouette optimization
- Proof of threshold convergence
- Validation using interpolation theory and Chebyshev approximation

---

## 📄 Report

The complete project report explains:

- Mountain Clustering
- Improved Mountain Clustering
- SOC Algorithm
- Mathematical derivations
- Image segmentation experiments
- Performance comparison
- Convergence proofs

---
