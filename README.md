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
│   ├── raw/
│   │   └── online_gaming_behavior_dataset.csv
│   └── processed/
│       └── cleaned_gaming_data.csv
├── notebooks/
│   ├── 01_cleaning_and_eda.ipynb
│   └── 02_analysis_and_modeling.ipynb
├── images/
│   └── (exported charts used in presentation)
├── README.md
└── requirements.txt
