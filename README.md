# Navapur Delivery Time Prediction

A machine learning project developed for the AI Confluence 2026 Hackathon at IIT Guwahati. The goal is to predict food delivery times using information about orders, restaurants, delivery locations and riders.

## About the Project

I participated in the online category as an individual. I started with a simple regression model and gradually improved the predictions through data preprocessing, feature engineering, model experimentation and ensembling.

## Dataset

The competition provided:
- 77,382 training records
- 33,061 test records
- Target variable: `delivery_minutes`
- Evaluation metric: Root Mean Squared Error (RMSE)

Only the competition-provided datasets were used for model development.

## Methodology

1. Cleaned inconsistent categorical values and handled missing data.
2. Standardized different timestamp formats and extracted time-related features.
3. Calculated geographical distances between restaurants and delivery locations.
4. Created features representing local order demand, restaurant locations, rider workload and route activity.
5. Experimented with CatBoost and LightGBM regression models.
6. Combined selected models and applied residual correction to improve prediction accuracy.
7. Trained the final selected models on the complete training dataset.

## Results

| Metric | Result |
|---|---:|
| Initial public RMSE | 9.57161 |
| Best development validation RMSE | 5.67597 |
| Best public leaderboard RMSE | 5.66033 |
| Public online rank | 6th |
| Public RMSE reduction | 40.9% |

The development validation score was used for model selection. The public leaderboard rank is provisional and does not represent the final private ranking.

## Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- CatBoost
- LightGBM
- SciPy
- Google Colab

## How to Reproduce

1. Open the [final notebook in Google Colab](https://colab.research.google.com/github/shyamalchoudhury/navapur-delivery-time-prediction/blob/f8fc3e4e421a00de8e5796a855a44c6ce69d796b/AI_Confluence_2026_Fleet_Ensemble.ipynb).
2. Run the dependency installation cell.
3. Upload the official `train.csv` and `test.csv` files.
4. Run the notebook cells in sequence.
5. Download the generated `submission_fleet_best.csv`.

Full training on a CPU can take substantial time.

## Project Files

- `AI_Confluence_2026_Fleet_Ensemble.ipynb` — Final model pipeline and reproduction steps.
- `submission_fleet_best.csv` — Final candidate predictions.

## Key Learnings

This project helped me understand how data quality, feature engineering, model selection and validation influence the accuracy of a machine learning model. Geographical and operational features were particularly useful in improving delivery time predictions.

AI coding assistance was used during development and experimentation.

## Author

**Shyamal Choudhury**  
MCA Student | AI & Machine Learning Enthusiast  
Royal Global University, Assam
