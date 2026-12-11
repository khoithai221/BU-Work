# Predicting House Sale Prices in Florida

A team project for **BA810 Supervised Machine Learning** at Boston University. We built and compared regression models to predict the sale price of Florida homes from property size, rooms, lot area and location.

**Tools:** Python, scikit-learn, XGBoost, pandas, matplotlib, seaborn, Google Colab.

## Team

Tiffany Chen, Vina Liu, Khoi Thai, Chloe Yin.

## Finding 1: XGBoost predicts best

All models used the same 70/30 train-test split and the same preprocessing pipeline (median imputation, scaling, and one-hot encoding for city).

| Model | Evaluated on | RMSE | R² |
|---|---|---|---|
| Linear regression | 3-fold CV (training) | $174K | 0.72 |
| Ridge | 3-fold CV (training) | $177K | 0.71 |
| Lasso | 3-fold CV (training) | $174K | 0.72 |
| Decision tree, tuned | Test set | $166K | 0.77 |
| K-nearest neighbours, tuned | Test set | $154K | 0.80 |
| Random forest, tuned | Test set | $147K | 0.82 |
| **XGBoost, tuned** | **Test set** | **$142K** | **0.83** |

- **XGBoost** explains 83% of price variation, with an average error of about $142K against a natural price spread of about $330K.
- The three linear models perform almost identically, which suggests the main price drivers are close to linear.
- Tuning helped the decision tree the most (R² 0.61 → 0.77) and the other models only slightly.

## Finding 2: location and size drive price

![Correlation heatmap of numeric features](images/fig02-feature-correlation.png)

- **House size, bathrooms and the ZIP code's average price** have the strongest links to price.
- A single engineered feature, `zip_average_price`, captures neighbourhood value without one-hot encoding thousands of ZIP codes.
- Other engineered features: `house_lot_ratio`, `room_per_sqft`, `room_house_ratio` and `years_since_sold`.

## Data and cleaning

- **[USA Real Estate dataset](https://www.kaggle.com/datasets/ahmedshahriarsakib/usa-real-estate-dataset):** 2.2 million US listings, filtered to Florida sales (51,801 homes after cleaning).
- Dropped sparse or very high-cardinality columns (`brokered_by`, `street`).
- Removed rows with missing values and unrealistic records (lot size of 0).
- Capped price at the 1st and 99th percentiles, so a few luxury sales don't dominate training:

![Price distribution before and after capping](images/fig01-price-capping.png)

## Files

- `BA810-Predicting-House-Sale-Prices-in-Florida.ipynb`: the full notebook, with exploration, cleaning, every model, tuning and conclusions.
- `images/`: the two charts above, exported from the notebook.

## Limits

- `zip_average_price` was calculated on the full dataset before the train-test split, so it includes test-set prices. That can make test scores look somewhat better than they would be on truly new homes. Computing it from training data only would fix this.
- The linear models and the decision tree baseline were scored with cross-validation on the training set, not on the test set, so their numbers aren't directly comparable with the test-set rows.
- Capping prices means the models aren't trained to predict the most extreme luxury or distressed sales.

## AI disclosure

ChatGPT was used to check grammar and flow, and to review code and model outputs.
