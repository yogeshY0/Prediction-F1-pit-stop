# 🏎️ F1 Pit Stop Prediction

## Project Overview
Predicted F1 pit stops using machine learning.
Achieved **AUC = 0.9463** | **Rank 834 ** on Kaggle

## What I did
- Exploratory Data Analysis (EDA)
- Feature Engineering (Compound_x_Race, TyreLife_x_Stint)
- Multiple Encoding techniques (One-Hot, Target, Frequency)
- Feature Selection using Mutual Information
- XGBoost → LightGBM (improved AUC by 0.0035)
- Handled imbalanced data (80/20 split)

## Results
| Model | AUC Score |
|-------|-----------|
| XGBoost | 0.9428 |
| LightGBM | 0.9463 |

## Tech Stack
- Python, Pandas, NumPy
- XGBoost, LightGBM
- Scikit-learn
- Matplotlib, Seaborn

## Links
- [Kaggle Notebook](https://www.kaggle.com/competitions/playground-series-s6e5/leaderboard)
- [Competition](https://kaggle.com/competitions/playground-series-s6e5)
