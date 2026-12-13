# Predicting NBA Team Success

Does three-point shooting predict how often an NBA team wins, and is it **accuracy** or **volume** that matters?

▶ [Watch the presentation](https://drive.google.com/file/d/1brhHhVZ7bRViV-XwL2tHiBtLrJ-WVWCu/view) · [Project page](https://dylandjoko.page/nba-success-prediction.html)

## Data
About 12,000 regular-season games from 2010–2019, joined into 300 team-seasons.
Source: [ADD DATA SOURCE]

## Methods
- Exploratory analysis of shooting, defense, and win percentage
- Correlation and multiple regression, controlling for two-point shooting and defense
- 500 repeated 80/20 train/test splits
- Out-of-sample test on the 2021–2023 seasons

## Key findings
- Three-point percentage vs. win percentage: **r = 0.53**, significant after controls (**p < 0.001**)
- Accuracy explained about **28%** of the variation in winning; volume explained about **4%**
- The model reached **R² = 0.75** on unseen seasons

## Files
| File | What it is |
|---|---|
| `Data.ipynb` | Data cleaning and validation |
| `Project.ipynb` | Full analysis and conclusions |
