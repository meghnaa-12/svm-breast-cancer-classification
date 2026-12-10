# Breast Cancer Classification using Support Vector Machine (SVM)

A Machine Learning project demonstrating binary classification of breast cancer tumors (**Malignant** vs. **Benign**) using a non-linear Support Vector Classifier (`SVC`) and visualizing its 2D decision boundary.

## Project Overview
- **Dataset:** Built-in Breast Cancer Wisconsin dataset from `scikit-learn` (`569` samples). No external CSV download is required.
- **Feature Selection:** Uses the first two features (`mean radius` and `mean texture`) to enable clear 2D plotting of the decision boundary.
- **Model & Hyperparameters:** `SVC(kernel="rbf", gamma=0.5, C=1)` — uses the Radial Basis Function (RBF) kernel to capture non-linear separation between classes.
- **Visualization:** Plots predicted class regions using `DecisionBoundaryDisplay` (`Spectral` colormap) overlaid with actual data points via Matplotlib scatter plot.

## Tech Stack
- **Python 3**
- **Scikit-learn** (`SVC`, `load_breast_cancer`, `DecisionBoundaryDisplay`)
- **Matplotlib**
- **NumPy & Pandas**

## How to Run
1. Open `SVM_Cancer.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Ensure required libraries are installed:
   ```bash
   pip install scikit-learn matplotlib numpy pandas
