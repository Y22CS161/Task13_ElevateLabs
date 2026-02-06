# Task 13 – PCA: Dimensionality Reduction

# Objective
The objective of this task is to apply Principal Component Analysis (PCA) for dimensionality reduction and analyze its impact on model performance. This task demonstrates feature reduction, variance analysis, and comparison of classification accuracy before and after PCA.

# Dataset Used
- Scikit-learn Digits Dataset
- Contains 1797 samples of handwritten digits (0–9).
- Each image is represented as an 8×8 pixel grid flattened into 64 features.

# Tools & Libraries
- Python
- NumPy
- Matplotlib
- Scikit-learn
- VS Code (Jupyter Notebook)

# Steps Performed
- Dataset Loading & Inspection
- Loaded the digits dataset using load_digits().
- Feature Scaling
- Applied StandardScaler to normalize feature values.
- PCA Application
- Applied PCA with different numbers of components.
- Calculated explained variance ratios.
- Explained Variance Analysis
- Plotted explained variance and cumulative explained variance.
- Model Training Without PCA
- Trained Logistic Regression using original features.
- Model Training With PCA
- Reduced dimensionality using PCA and trained the model again.
- Accuracy Comparison
- Compared classification accuracy before and after dimensionality reduction.
- Visualization
- Visualized data in 2D using PCA components.

# Key Insights
- PCA reduces dimensionality while preserving most of the data variance.
- A smaller number of components can maintain similar accuracy.
- PCA improves computational efficiency and reduces redundancy.
- Visualization helps understand data distribution in reduced dimensions.

# Final Outcome
Principal Component Analysis was successfully applied to reduce feature dimensions and evaluate its impact on classification performance. The task provided practical understanding of dimensionality reduction techniques and variance-based feature transformation.

# Repository Contents
Task13_PCA_DimensionalityReduction.ipynb – Notebook with full workflow