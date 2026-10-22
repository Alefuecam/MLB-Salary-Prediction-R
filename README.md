# MLB Player Salary Analysis — Machine Learning in R

**Linear Regression | Principal Component Analysis | Principal Component Regression | R | Statistical Modeling**

## Overview

This project investigates the relationship between Major League Baseball (MLB) player performance statistics and player salaries using statistical learning techniques.

Developed as the final project for the **Machine Learning in Practice** course at the **London School of Economics and Political Science (LSE) Summer School**, in 2023.

The analysis uses the `Hitters` dataset from the `ISLR` package in R to examine how player performance statistics relate to salaries and whether dimensionality reduction can improve regression modeling.

The project compares traditional multiple linear regression with Principal Component Regression (PCR), evaluating the trade-off between model complexity, predictive performance, and interpretability.

## Research Objective

The primary research question is:

**Which baseball performance statistics are associated with player salaries, and can dimensionality reduction improve regression modeling?**

Player contracts represent significant financial decisions for professional sports organizations. Statistical analysis can help identify relationships between performance metrics and compensation.

The study explores both recent performance statistics and career-long achievements to better understand these relationships.

## Dataset

**Dataset:** `Hitters`  
**Source:** `ISLR` R package  
**Response Variable:** `Salary`

The dataset contains information about MLB players, including:

- At-bats, hits, home runs, runs, and RBIs.
- Walks and years of professional experience.
- Career statistics such as career hits, home runs, and RBIs.
- Defensive statistics including putouts, assists, and errors.
- Player salary information.

The analysis focuses on numerical variables and excludes categorical variables from the regression models.

## Methodology

### 1. Multiple Linear Regression

A multiple linear regression model was developed as a baseline to evaluate relationships between player statistics and salary.

The model was assessed using:

- R-squared and adjusted R-squared.
- Residual standard error.
- Mean squared error (MSE).
- Root mean squared error (RMSE).
- Statistical significance tests.
- Residual and Q-Q plots.

The initial analysis identified statistically significant associations involving variables such as at-bats, hits, and putouts.

### 2. Principal Component Analysis (PCA)

PCA was applied to explore dimensionality reduction and identify patterns within the numerical predictors.

The analysis included:

- Scaling numerical variables before PCA.
- Examining explained variance.
- Analyzing principal component loadings.
- Comparing different numbers of principal components.
- Evaluating the information lost through dimensionality reduction.

**Data leakage prevention:** The analysis describes fitting PCA using the training data rather than the complete dataset before model evaluation.

### 3. Principal Component Regression (PCR)

Three PCR models were examined using different numbers of principal components:

- **3 components:** Significant dimensionality reduction while retaining approximately 80% of the variance, as reported in the paper.
- **4 components:** A balance between dimensionality reduction and reported model fit.
- **13 components:** Retains substantially more variance but introduces concerns about model complexity and potential overfitting.

These models were compared against the original multiple linear regression baseline.

## Results and Discussion

The analysis explored four regression configurations:

| Model | Reported R² | Main Consideration |
|---|---:|---|
| Original linear regression | 0.6349 | Greater predictor interpretability |
| PCR — 3 components | 0.8111 | Substantial dimensionality reduction |
| PCR — 4 components | 0.8692 | Strong reported fit with fewer dimensions |
| PCR — 13 components | 1.0000 | Potential overfitting |

*The values above are reproduced from the original paper's comparison table. The paper contains inconsistencies between some reported error metrics, so these figures should not be interpreted as independently validated test-set performance.*

### Key Findings

- The baseline regression indicated statistically significant relationships between certain baseball statistics and salaries.
- PCA provided a way to reduce the dimensionality of the predictor space.
- The four-component model was favored in the original analysis as a compromise between model fit and dimensionality reduction.
- The 13-component model raised concerns about overfitting despite its exceptionally high reported R-squared.
- Principal component models can sacrifice interpretability because their predictors are combinations of the original variables.
- Residual analysis revealed potential issues including heteroscedasticity and departures from normality.

## Conclusions

The project demonstrates how regression techniques and dimensionality reduction can be applied to sports analytics.

The original analysis favored the four-component PCR model when prioritizing predictive modeling, while recognizing that the baseline linear regression was easier to interpret.

The study also highlights the importance of considering model complexity, potential overfitting, and the distinction between model fit and generalization.

Further work could include evaluating nonlinear regression models, improving validation procedures, and reassessing model performance using consistent out-of-sample metrics.

## Technologies Used

| Technology | Purpose |
|---|---|
| R | Statistical programming and data analysis |
| RStudio | Development environment |
| ISLR | Baseball dataset |
| Linear Regression | Baseline statistical modeling |
| PCA | Dimensionality reduction |
| PCR | Regression using principal components |
| R Markdown | Reproducible analysis and reporting |
| LaTeX | Report preparation |

## Project Files

The repository contains the original coursework and supporting analysis files:

- **[Final Research Paper (PDF)](MLB_Salary_Analysis_Final_Paper.pdf)** — Complete analysis, graphs, model comparisons, and conclusions.
- **R Markdown (`.Rmd`)** — Source analysis and R code.
- **HTML (`.html`)** — Rendered analysis output.
- **LaTeX (`.tex`)** — Supporting report source.
- **Word (`.docx`)** — Original submitted research paper.

## Skills Demonstrated

- Statistical modeling and regression analysis.
- Principal Component Analysis and dimensionality reduction.
- Model comparison and evaluation.
- Data preprocessing and feature selection.
- Residual diagnostics and statistical interpretation.
- R programming and data visualization.
- Technical research writing and presentation of analytical results.

## Academic Context

**Institution:** London School of Economics and Political Science (LSE Summer School)  
**Course:** Machine Learning in Practice  
**Year:** 2023  
**Project Type:** Final academic research project

This repository documents an academic application of machine learning and statistical analysis to a real-world sports analytics problem.
