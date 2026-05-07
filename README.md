# NBA MVP Predictor

Predicting NBA MVP voting using machine learning and historical player data.

## About This Project

I built this model to predict MVP vote share by analyzing what actually matters in MVP voting. Using data from 1980-2025, the model looks at player stats, advanced metrics, and team success to estimate MVP probability.

### Current 2026 Prediction

| Rank | Player | Team | Probability |
|------|--------|------|-------------|
| 1 | Shai Gilgeous-Alexander | OKC | 62.3% |
| 2 | Nikola Jokić | DEN | 36.7% |
| 3 | Giannis Antetokounmpo | MIL | 0.6% |

## Results

| Metric | Score |
|--------|-------|
| R² (Test) | 0.606 |
| MAE | 0.096 |
| CV R² | 0.610 ± 0.064 |

The model explains about 61% of MVP voting, which is actually solid for this problem. MVP voting is roughly 60% stats and 40% narrative (media storylines, voter fatigue, "it's his turn" arguments). No model can predict the narrative side, so 61% is close to the realistic ceiling.

## What Drives MVP Voting

Based on the model's feature importance:

1. VORP (Value Over Replacement) - 21.4%
2. Win Shares - 20.6%
3. PER - 13.8%
4. Team Wins - 10.9%
5. Margin of Victory - 5.0%

Not surprising that team success matters so much. You rarely see MVPs on losing teams.

## Project Structure

```
nba-mvp-predictor/
├── main.ipynb
├── data/
│   ├── Advanced.csv
│   ├── Player_Per_Game.csv
│   ├── Player_Award_Shares.csv
│   └── Team_Summaries.csv
├── outputs/
├── requirements.txt
└── README.md
```

## How to Run

1. Clone the repo
2. Install dependencies: `pip install pandas numpy scikit-learn`
3. Download data from [Kaggle](https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores) and put the CSVs in `data/`
4. Open `main.ipynb` and run all cells

## Approach

- Combined per-game stats with advanced metrics (PER, VORP, Win Shares, BPM)
- Merged player data with team records since team success heavily influences voting
- Used an ensemble of Gradient Boosting and Random Forest
- 80/20 train-test split with 5-fold cross-validation to avoid overfitting

## What I'd Add Next

- Incorporate All-Star selections as a feature
- Try to capture "narrative" somehow (team record improvement year-over-year?)
- Build a simple web dashboard

## Data

[Kaggle: NBA Stats 1947-Present](https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores)
