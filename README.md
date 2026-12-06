# Project B8: Kaggle Airbnb

**Authors:** Martin Rahuorg & Stefan Nezgoda  
**Course:** Introduction to Data Science

## Project Overview

This project uses **51,707 Airbnb observations from 10 European cities** to study how listing characteristics relate to accommodation prices and guest satisfaction.

### Research Objectives

1. **Price prediction:** Identify the main price predictors and compare regression models for predicting accommodation costs.
2. **Guest satisfaction:** Identify features associated with guest satisfaction and compare classifiers for predicting whether a listing receives a score of at least 95 out of 100.

## Dataset

The dataset contains information about Airbnb listings, including:

- Accommodation prices and room types
- Guest satisfaction and cleanliness ratings
- Location and distance to the city centre
- Nearby restaurants and attractions
- Host characteristics
- City-level economic and safety indicators

**Dataset:** airbnb_combined.csv

The original Airbnb data come from Kristóf Gyódi and Łukasz Nawaro’s
[dataset on Zenodo](https://doi.org/10.5281/zenodo.4446043).

## Repository Contents

| File | Description |
|---|---|
| `Goal1_final.ipynb` | Price prediction, regression model comparison, and analysis of price predictors. |
| `2nd_goal.ipynb` | Guest satisfaction classification, ROC curves, and comparison with and without cleanliness ratings. |
| `airbnb_combined.csv` | Combined dataset for the 10 European cities. |
| `README.md` | Project overview, results, and instructions for running the analysis. |

## Machine Learning Models

Training and test sets were split by location to keep observations from the same location together.

| Task | Models compared | Evaluation metrics |
|---|---|---|
| Price prediction | Ridge Regression, Decision Tree, K-Nearest Neighbors, Random Forest, Gradient Boosting | RMSE on log prices, R², median absolute percentage error |
| Guest satisfaction | Decision Tree, Random Forest, K-Nearest Neighbors, Linear SVM | Accuracy, precision, recall, ROC-AUC |

## Key Results

- **Price prediction.** Gradient Boosting achieved an R² of 0.758 and a median absolute percentage error of 16.6%. City and room type were the most important price predictors.
- **Guest satisfaction.** Linear SVM achieved the highest test ROC-AUC (0.873) among the four classifiers, with 80.01% accuracy and 84.20% recall.
- **Cleanliness.** Cleanliness had the strongest correlation with overall guest satisfaction (Pearson r ≈ 0.71). Removing it reduced ROC-AUC by about 0.10 for all four classifiers. Linear SVM still ranked first, with a ROC-AUC of 0.766.

## How to Reproduce

1. Clone the repository and enter the project directory:

   ```bash
   git clone https://github.com/shtefler/idsproject.git
   cd idsproject
   ```

2. Install the required Python packages:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `Goal1_final.ipynb` for price prediction or `2nd_goal.ipynb` for guest satisfaction classification. Run all cells in the selected notebook from top to bottom.
