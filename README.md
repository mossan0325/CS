# AADB Aesthetic Score Prediction (Attributes vs. MobileNetV3 Features)

This repository contains a graduate course project paper on **image aesthetic assessment** using the
**Aesthetic and Attributes Database (AADB)**.

## Overview
This project investigates **to what extent**:
- **human-labeled aesthetic attributes** (11 attributes in AADB), and
- **generic CNN image features** (MobileNetV3 Small, ImageNet-pretrained)

can explain/predict the **overall aesthetic score** of photographs.

## Setup in the Paper (High-level)
We compare three input settings:
1. **Attributes-only**: 11 aesthetic attributes
2. **Image-only**: 576-dim MobileNetV3 Small feature vector
3. **Combined**: concatenation of (1) and (2) → 587 dims

Common regression models are evaluated across settings:
- Linear Regression, Ridge Regression, MLP, Random Forest, LightGBM  
Metrics: MAE / RMSE / R²

## Key Findings (Summary)
- **Attributes-only** with LightGBM achieves strong performance (R² ≈ 0.87), indicating that
  the overall score in AADB is largely explainable by the 11 attributes.
- **Image-only** (MobileNetV3 features) performs substantially worse (best R² ≈ 0.49).
- **Naive concatenation** (attributes + image features) yields **little to no improvement**
  over attributes-only, suggesting limited marginal gains without more advanced fusion.

## Contents
- `CS_Final_Project.pdf` : Project paper (main artifact)

## Notes
- The experiments in the paper use the **Kaggle version of AADB** and report results on a fixed train/test split.
