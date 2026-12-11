# ML_CSE48

Machine Learning class notebooks: wine quality EDA, simple linear regression, and multiple linear regression.

## Contents

| File | Description |
|------|-------------|
| `Class1.ipynb` | Wine Quality EDA on `wine_dataset.csv` |
| `Class2.ipynb` | Simple linear regression from scratch |
| `Class3.ipynb` | Multiple linear regression using the Normal Equation |
| `wine_dataset.csv`, `winequality-red.csv`, `winequality-white.csv`, `winequality.names`, `wine.zip` | Wine quality dataset files |
| `req.txt` | Dependencies |

## Implemented

**Class1 – Wine Quality**
- Data understanding: `columns`, `head`, `tail`, `describe`
- Cleaning: missing value check, duplicate check (240 found), numeric datatype conversion
- Visualization: histograms with KDE, correlation heatmap, alcohol vs quality scatter plot, quality count plot

**Class2 – Simple Linear Regression**
- Least squares slope and intercept computed from sums and means
- Result: `b = 0.6`, `a = 2.2`
- Scatter plot with fitted regression line

**Class3 – Multiple Linear Regression**
- Bias column added, then `W = (XᵀX)⁻¹ XᵀY` computed step by step with NumPy
- Result: `W ≈ [24.23, 1.35, -0.11, -2.36]`