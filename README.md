# A Comparative Study of Statistical and Machine LearningBased Feature Selection for Heart Disease Risk Prediction

## Overview

This repository contains materials for the research project:
"A Comparative Study of Statistical and Machine Learning-Based Feature Selection for Heart Disease Risk Prediction".

This study provides a comprehensive comparison between statistical feature selection methods and machine learning-based approaches for predicting heart disease using clinical data.
The work focuses on the relationship between statistical significance, effect size, and predictive performance, highlighting the gap between interpretability and model accuracy in medical machine learning.

--- 

## Author
- **Yelizaveta Kabanova**
  
ORCID: https://orcid.org/0009-0001-2692-5066
Email: yelizavetakabanova@gmail.com

---

## Abstract

This study investigates the effectiveness of statistical and machine learning-based feature selection methods in predicting heart disease.

A structured experimental framework is used to compare:
- statistical hypothesis testing (Chi-square, Mann–Whitney U),
- effect size measures (Cramér’s V, Cliff’s Delta),
- machine learning feature selection techniques (L1 regularization, Random Forest importance).

The results demonstrate that statistically significant features do not necessarily lead to optimal predictive performance, while machine learning-based feature selection provides superior results.

The findings highlight the importance of combining statistical interpretability with predictive modeling in clinical decision support systems.

---

## Motivation

This study investigates whether statistically selected feature selection methods can outperform
standard machine learning-based approaches in terms of predictive performance and interpretability in
heart disease prediction models.

The primary objective of this study is to assess the effectiveness of various feature selection methods
in predicting heart disease.

--- 

## Research questions and hypotheses

- **RQ1:** Can statistically selected clinical features improve predictive performance and
interpretability of heart disease models?
- **RQ2:** How do statistically selected features compare to features selected using standard
machine learning methods?
- **H1:** Features selected based on statistical significance will improve predictive performance
compared to features selected using machine learning methods.
- **H2:** Derived features capturing interactions between variables improve model performance compared to using only individual features.

--- 

## Methodology

This study follows an experimental framework consisting of the following stages:
- Exploratory Data Analysis (EDA).
- Data Preprocessing.
- Statistical hypothesis testing.
- Feature selection.
- Model training and evaluation.
- Comparative analysis of results


### Data
- Dataset: UCI Heart Disease Dataset (Kaggle).
- Samples: 1025.
- Features: 14 clinical + engineered interactions.
- Target: Binary (presence/absence of heart disease).
- Balanced dataset (~51% / 49%).


### Methods
- **Statistical:**
	- Chi-square test;
	- Mann–Whitney U test;
  - Cramér’s V;
  - Cliff’s Delta;
  - FDR (Benjamini–Hochberg);
- **Machine Learning:**
  - Logistic Regression (L1);
  - Random Forest.



### Feature Selection Approaches:
The following feature sets were evaluated:
- Baseline Features — all original variables.
- Statistical Features — selected via hypothesis testing + effect size.
- Extended Features — statistical + interaction terms.
- ML L1 Features — selected using L1-regularized Logistic Regression.
- ML RF Features — selected using Random Forest importance.


### Evaluation Metrics
- Accuracy.
- F1-score.
- ROC-AUC (main metric).
- 5-fold Cross-Validation (mean + std).

----

## Key Results

| Feature Set          | Model               | AUC        |
| -------------------- | ------------------- | ---------- |
| L1-selected features | Random Forest       | **0.9773** |
| Baseline             | Random Forest       | 0.9770     |
| Extended             | Random Forest       | 0.9722     |
| Statistical          | Random Forest       | 0.9454     |
| L1-selected features | Logistic Regression | 0.9212     |


![ROC curves comparison](figures/roc-curves.png)


### Key Findings
- Machine learning-based feature selection outperforms statistical selection.
- Statistical significance ≠ predictive usefulness.
- Random Forest consistently outperforms Logistic Regression.
- Interaction features show limited benefit.
- Model choice has greater impact than feature selection method.

---

## Files:
- **Full paper available here:** paper/heart-disease-feature-selection-study.pdf.

---

## License

This project is shared for research and educational purposes.


