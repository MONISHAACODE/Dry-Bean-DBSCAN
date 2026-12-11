# Dry Bean Clustering using DBSCAN

## Project Overview
This project implements DBSCAN (Density-Based Spatial Clustering of Applications with Noise) on the Dry Bean dataset using Python.

DBSCAN is an unsupervised machine learning algorithm that identifies clusters based on data density and detects noise points.

## Dataset Information
- Dataset: Dry Bean Dataset
- Learning Type: Unsupervised Learning
- Records after duplicate removal: 3,020
- Numerical Features: 15
- Missing Values: No missing values

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Importing required libraries
2. Loading the Dry Bean dataset
3. Exploring the dataset
4. Checking and removing duplicate values
5. Checking missing values
6. Selecting numerical features
7. Applying StandardScaler for feature scaling
8. DBSCAN hyperparameter tuning
9. Selecting the best parameters using Silhouette Score
10. Applying the final DBSCAN model
11. Identifying clusters and noise points
12. Visualizing the clustering results
13. Evaluating the model using Silhouette Score and noise percentage

## Data Preprocessing
- Removed 15 duplicate records.
- Checked missing values.
- Selected 15 numerical features.
- Applied StandardScaler to bring features to a similar scale.
- Did not remove outliers before DBSCAN because DBSCAN can identify noise points itself.

## DBSCAN Algorithm

DBSCAN stands for Density-Based Spatial Clustering of Applications with Noise.

It uses two important parameters:

- **eps:** Maximum distance between two points to be considered neighbors.
- **min_samples:** Minimum number of points required to form a dense region.

Unlike K-Means, DBSCAN does not require the number of clusters to be specified in advance.

## Hyperparameter Tuning

Tested different combinations of:
- eps values: 0.1 to 2.0
- min_samples values: 3, 4, 5, 6, 7, 8 and 10

The best parameter combination was selected based on the Silhouette Score, while also considering the number of clusters and noise points.

## Model Evaluation
Evaluated the DBSCAN model using:
- Number of clusters
- Number of noise points
- Noise percentage
- Silhouette Score

## Conclusion

DBSCAN was implemented on the Dry Bean dataset to identify density-based clusters and noise points.

The project demonstrates how DBSCAN works, how its hyperparameters affect clustering results, and how to evaluate clustering performance.

## Author
**Monisha R**

GitHub: https://github.com/MONISHAACODE
