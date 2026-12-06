# Project B8: Kaggle Airbnb

**Authors:** Martin Rahuorg & Stefan Nezgoda  
**Course:** Introduction to Data Science

## Project Overview

This project analyzes **51,707 Airbnb listings across 10 European cities** to investigate which characteristics influence accommodation prices and guest satisfaction.

### Research Objectives

1. **Price Prediction:** Identify factors affecting Airbnb prices and develop regression models to predict accommodation costs.
2. **Guest Satisfaction:** Investigate which listing characteristics influence guest satisfaction and develop classification models to predict whether a listing receives a satisfaction score of at least 95.

## Dataset

The dataset contains information about Airbnb listings, including:

- Accommodation prices and room types
- Guest satisfaction and cleanliness ratings
- Location and distance to the city centre
- Nearby restaurants and attractions
- Host characteristics
- City-level economic and safety indicators

**Dataset:** `airbnb_combined.csv`

The original Airbnb data come from Kristóf Gyódi and Łukasz Nawaro’s
[dataset on Zenodo](https://doi.org/10.5281/zenodo.4446043).

## Machine Learning Models

### Regression
- Ridge Regression
- Decision Tree
- K-Nearest Neighbors
- Random Forest
- Gradient Boosting

**Evaluation metrics:** RMSE and R²

### Classification
- Decision Tree
- Random Forest
- K-Nearest Neighbors
- Support Vector Machine (SVM)

**Evaluation metrics:** Accuracy and ROC-AUC

## Key Results

- Gradient Boosting achieved an R² of 0.758 and a median absolute percentage error of 16.6%. City and room type were the most important price predictors.
- The linear SVM achieved the highest test ROC-AUC (0.863) among the four classifiers, with 78.7% accuracy and 84.0% recall.
- Cleanliness had the strongest correlation with overall guest satisfaction (Pearson r ≈ 0.71).



##  How to Reproduce

1. Clone the repository:

   ```bash
   git clone https://github.com/shtefler/idsproject.git
   ```

2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Open the Jupyter Notebook.

4. Run all cells in order to reproduce the analysis and results.
