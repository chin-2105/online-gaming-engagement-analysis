# online-gaming-engagement-analysis

Online Gaming Behavior and Player Engagement

An Introduction to Data Analytics final project examining player habits, in-game purchases, and playtime across game genres to predict player engagement levels.

## Research Questions
1. **Predicting Engagement:** Which player behaviors best predict `EngagementLevel` (`Low`, `Medium`, `High`), and how do models compare against a baseline that always predicts `"Medium"` (~48% accuracy) and against a model without `SessionsPerWeek` and `AvgSessionDurationMinutes` (to test for data leakage)?
2. **Purchases & Engagement:** Is making in-game purchases (`InGamePurchases`) associated with `EngagementLevel`?
3. **Playtime Across Genres:** Does `PlayTimeHours` differ across `GameGenre` categories?

## Dataset
- **Name:** Online Gaming Behavior Insights Dataset
- **Source:** Kaggle — `https://www.kaggle.com/datasets/wasiqaliyasir/online-gaming-behavior-insight`
- **Date Accessed:** November 11, 2026
- **Size:** 40,034 rows and 13 columns
- **Unit of Observation:** Each row represents one player (`PlayerID`) and summarizes their gaming behavior and attributes.

## Repository Structure
```text
├── data/
│   ├── gaming_cleaned.csv
│   └── online_gaming_behavior_dataset.csv
├── figures/
│   └── boxplots_numeric.png
│   └── confusion_matrices.png
│   └──correlation_heatmap.png
│   └──engagement_distribution.png
│   └──feature_importances.png
│   └──histograms_numeric.png
│   └──playtime_by_genre.png
│   └──purchase_rate_by_engagement.png
│   └──qqplots_playtime_by_genre.png
│   └──scatterplot_result.png
│   └──sessions_duration_by_engagement.png
├── notebooks/
│   ├── 01_cleaning_eda.ipynb
│   └── 02_statistical_tests.ipynb
│   └── 03_prediction_model.ipynb
├── .gitignore
├── README.md
└── requirements.txt
