# Spectral Clustering & Numerical Computing Toolkit

A Python-based collection of implementations and experiments exploring linear algebra techniques, clustering algorithms, numerical methods, and performance optimization for data analysis.

## Overview

This project explores how concepts from linear algebra can be applied to machine learning and computational data analysis. It includes implementations of clustering algorithms, matrix-based methods, evaluation metrics, and numerical optimization techniques.

## Features

- **K-Means Clustering:** Implementation of the K-Means algorithm using NumPy.
- **Spectral Clustering:** Graph-based clustering using the normalized graph Laplacian, eigenvalue decomposition, and K-Means.
- **Clustering Evaluation:** Contingency-table construction and clustering evaluation metrics.
- **Point Cloud Processing:** Implementation of Chamfer distance and rigid transformations using linear algebra.
- **Performance Optimization:** Experiments with computational acceleration and optimized numerical operations.
- **MNIST-Related Experiments:** Data analysis and clustering experiments involving handwritten digit data.

## Technical Stack

- **Language:** Python
- **Numerical Computing:** NumPy
- **Machine Learning:** Scikit-learn
- **Visualization:** Matplotlib
- **Parallel Computing:** Joblib
- **Performance Optimization:** Numba

## Project Structure

```text
.
├── datasets/
├── kmeans.py
├── spectral.py
├── metrics.py
├── mnist.py
├── speedup.py
├── validate.py
├── Project.pdf
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/m-amirpour/spectral-clustering-numerical-computing.git
cd spectral-clustering-numerical-computing
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install numpy scipy scikit-learn matplotlib joblib numba
```

## Core Concepts

This project provides practical implementations and experiments involving:

- Matrix operations and eigenvalue decomposition
- Graph Laplacians and spectral methods
- Distance metrics and geometric transformations
- Clustering algorithms and evaluation
- Numerical computation and performance optimization

## Motivation

The goal of this project was to explore the practical applications of linear algebra in machine learning, understand the mathematical foundations behind clustering algorithms, and investigate ways to improve the efficiency of numerical computations.

## Author

**Muhammad Mahdi Amirpour**

GitHub: [@m-amirpour](https://github.com/m-amirpour)
