# 📊 Sales Prediction — Multiple Linear Regression in R

![R](https://img.shields.io/badge/Language-R-276DC3?style=flat-square&logo=r&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
![Dataset](https://img.shields.io/badge/Dataset-Advertising-orange?style=flat-square)

> **Full econometric pipeline**: EDA → OLS modelling → 6 Gauss-Markov hypothesis tests → model selection → prediction with confidence/prediction intervals.

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Dataset](#-dataset)
3. [Methodology](#-methodology)
4. [Results](#-results)
5. [Project Structure](#-project-structure)
6. [Requirements](#-requirements)
7. [Usage](#-usage)
8. [Key Findings](#-key-findings)
9. [Author](#-author)

---

## 🎯 Project Overview

This notebook implements a **rigorous Multiple Linear Regression (MLR)** study using the classic Advertising dataset. The analysis goes beyond simple model fitting — it covers the full OLS (Ordinary Least Squares) validation pipeline as taught in econometrics courses, including formal hypothesis testing for each Gauss-Markov assumption.

**Target variable:** `Sales` (in thousands of units)  
**Predictors:** `TV`, `Radio`, `Newspaper` (advertising budgets in k$)

---

## 📦 Dataset

| Feature | Description |
|---|---|
| **Source** | [Advertising Dataset — Kaggle](https://www.kaggle.com/datasets/bumba5341/advertisingcsv) |
| **Observations** | 200 |
| **Variables** | 4 (TV, Radio, Newspaper, Sales) |
| **Missing values** | None |

```
adv <- read.csv("Advertising.csv")
# Variables: TV | Radio | Newspaper | Sales
```

---

## 🔬 Methodology

### 1. Exploratory Data Analysis (EDA)
- Descriptive statistics (mean, std, CV, skewness)
- Boxplots for outlier detection (IQR method)
- Histograms with KDE overlays
- Bivariate scatter plots with simple regression lines
- Full Pearson correlation matrix

### 2. Theoretical Framework — OLS
The estimated model:

$$\hat{Sales} = \hat{\beta}_0 + \hat{\beta}_1 \cdot TV + \hat{\beta}_2 \cdot Radio + \hat{\beta}_3 \cdot Newspaper + \hat{\varepsilon}$$

The OLS estimator:

$$\hat{\boldsymbol{\beta}} = (\mathbf{X}^\top \mathbf{X})^{-1} \mathbf{X}^\top \mathbf{Y}$$

### 3. Model Fitting & Interpretation
- Full model: `lm(Sales ~ TV + Radio + Newspaper)`
- Coefficient estimates with 95% confidence intervals
- t-tests per coefficient, global F-test, R², adjusted R², RSE

### 4. Gauss-Markov Hypothesis Validation

| # | Hypothesis | Method |
|---|---|---|
| H1 | Linearity | Residuals vs. Fitted + Lowess |
| H2 | Zero mean errors | Analytical (guaranteed by intercept) |
| H3 | Normality of residuals | Shapiro-Wilk + KS test + QQ-plot |
| H4 | Homoscedasticity | Breusch-Pagan test + White test |
| H5 | No autocorrelation | Durbin-Watson + Breusch-Godfrey + ACF |
| H6 | No multicollinearity | VIF + Condition Number |

### 5. Model Selection & Refinement
- Elimination of `Newspaper` (p-value ≈ 0.86, non-significant)
- Nested F-test between full and reduced models
- AIC/BIC comparison
- Reduced model: `lm(Sales ~ TV + Radio)`

### 6. Prediction
- Predictions for 6 hypothetical advertising budget profiles
- 95% Confidence Intervals (on E[Y|X])
- 95% Prediction Intervals (for individual observations)
- Response surface heatmap (TV × Radio grid)
- Performance metrics: MAE, RMSE, MAPE

---

## 📈 Results

### Final Model

$$\hat{Sales} = 2.921 + 0.0458 \cdot TV + 0.1885 \cdot Radio$$

### Model Performance

| Metric | Full Model | Reduced Model ✅ |
|---|---|---|
| R² | 0.8972 | 0.8962 |
| Adjusted R² | 0.8956 | 0.8962 |
| RSE | 1.686 | 1.681 |
| AIC | Higher | **Lower ✅** |
| BIC | Higher | **Lower ✅** |

### Gauss-Markov Hypotheses — Summary

| Hypothesis | Test | Verdict |
|---|---|---|
| H1 — Linearity | Graphical | ✅ Validated |
| H2 — E(ε) = 0 | Analytical | ✅ Validated |
| H3 — Normality | Shapiro-Wilk | ✅ Validated |
| H4 — Homoscedasticity | Breusch-Pagan | ✅ Validated |
| H5 — No autocorrelation | Durbin-Watson ≈ 2 | ✅ Validated |
| H6 — No multicollinearity | VIF < 5 | ✅ Validated |

---

## 📁 Project Structure

```
sales-prediction-using-r/
│
├── sales-prediction-using-r.ipynb   # Main notebook (R kernel)
├── Advertising.csv                  # Dataset (local fallback)
└── README.md                        # This file
```

> The notebook auto-detects the Kaggle environment. If running locally, place `Advertising.csv` in the same directory.

---

## ⚙️ Requirements

### R Packages

```r
packages <- c(
  "corrplot",   # Correlation matrix visualization
  "lmtest",     # Breusch-Pagan, Breusch-Godfrey tests
  "car",        # VIF, Durbin-Watson test
  "ggplot2",    # Advanced graphics
  "GGally",     # Pairs plot
  "dplyr",      # Data manipulation
  "gridExtra",  # Plot layout
  "nortest"     # Normality tests
)
```

All packages are auto-installed at runtime if not already available.

### Environment

- R ≥ 4.0
- Jupyter Notebook with IRkernel **or** RStudio **or** Kaggle Notebooks

---

## 🚀 Usage

### Option 1 — Kaggle (recommended)

Upload the notebook directly to [Kaggle](https://www.kaggle.com/) with the Advertising dataset attached. The path is auto-detected.

### Option 2 — Local (RStudio / Jupyter)

```bash
# Clone the repository
git clone https://github.com/<your-username>/sales-prediction-using-r.git
cd sales-prediction-using-r

# Place Advertising.csv in the project root
# Open the notebook in RStudio or Jupyter with IRkernel
```

### Option 3 — Jupyter with IRkernel

```bash
# Install IRkernel if needed
install.packages("IRkernel")
IRkernel::installspec()

# Launch
jupyter notebook sales-prediction-using-r.ipynb
```

---

## 💡 Key Findings

- **Radio is ~4× more efficient than TV** at equal budget: each additional k$ in Radio generates +189 units sold vs. +46 for TV.
- **Newspaper has no statistically significant effect** on sales (p ≈ 0.86). Budget reallocation from Newspaper to Radio is recommended.
- The reduced model `Sales ~ TV + Radio` explains **~90% of sales variance** with all OLS assumptions validated.
- The OLS estimator is **BLUE** (Best Linear Unbiased Estimator) under verified Gauss-Markov conditions.

---

## 👤 Author

**Mohamed El Otmany**  
2nd-year Engineering Student — Finance & Actuarial Science  
FST Errachidia

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?style=flat-square&logo=kaggle)](https://kaggle.com/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github)](https://github.com/)

---

*If this notebook was useful to you, consider upvoting ⬆ on Kaggle — thank you!*
