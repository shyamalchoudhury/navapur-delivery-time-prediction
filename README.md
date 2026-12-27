![AI Confluence 2026 - IIT Guwahati](./preview.png)

# Navapur delivery time prediction

**AI Confluence 2026 Hackathon · IIT Guwahati · Solo online entry**

How long will a food order take to arrive? I used restaurant, rider, location and order data to predict `delivery_minutes` for 33,061 orders in Navapur.

[Explore the notebook](AI_Confluence_2026_Fleet_Ensemble.ipynb) · [Open in Colab](https://colab.research.google.com/github/shyamalchoudhury/navapur-delivery-time-prediction/blob/f8fc3e4e421a00de8e5796a855a44c6ce69d796b/AI_Confluence_2026_Fleet_Ensemble.ipynb)

## Results

**13th overall on the private leaderboard** for prediction performance in the AI Confluence 2026 team report. Judging and awards were separate.

| Metric | Public (~30% of orders) | Private (~70% of orders) |
|---|---:|---:|
| Overall rank | 15th | 13th |
| RMSE (minutes) | 5.66033 | 5.58884 |
| Mean absolute error (minutes) | 3.79736 | 3.80181 |
| Median absolute error (minutes) | 2.62775 | 2.68592 |
| Within 5 minutes | 75.4% | 75.0% |
| Within 10 minutes | 93.5% | 93.6% |

The eighth submission earned both best scores. Public RMSE fell **40.9%** from 9.57161 to 5.66033 across eight submissions. My best development validation RMSE was 5.67597 minutes.

On the private split, 6.4% of estimates missed by more than 10 minutes. Those orders accounted for 56.4% of total squared error. My next step would be to compare the frequency of these large misses by time of day and trip distance.

## Approach

I used only the competition data, including 77,382 labeled training rows.

1. Standardize timestamps, clean categorical labels and handle missing values.
2. Calculate pickup-to-drop-off distances and extract time features.
3. Describe the delivery context with local order demand, restaurant locations, rider workload and route activity.
4. Compare CatBoost and LightGBM models, combine predictions and model residual errors.
5. Retrain selected models on all labeled rows and blend predictions for the test set.

## Run the pipeline

Open the Colab link above, run the dependency cell and upload the official `train.csv` and `test.csv`. Run the remaining cells in order. Allow substantial time for CPU training.

Download `submission_fleet_best.csv`. The notebook checks for 33,061 rows, two columns, unique order IDs and finite delivery estimates.

**Tools** · Python, pandas, NumPy, SciPy, scikit-learn, CatBoost, LightGBM and Google Colab.

## Author

[Shyamal Choudhury](https://github.com/shyamalchoudhury) · MCA student, Royal Global University, Assam

I used AI coding assistance during development and experimentation.
