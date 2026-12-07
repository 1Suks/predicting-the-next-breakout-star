# ⚽ Predicting the Next Breakout Star

### A Machine Learning Approach to Football Player Performance and Talent Identification

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-XGBoost-orange)
![SHAP](https://img.shields.io/badge/Explainable%20AI-SHAP-purple)
![Plotly](https://img.shields.io/badge/Visualization-Plotly-blue)
![Status](https://img.shields.io/badge/Project-Completed-success)

**Author:** Hope Suka

##  Live Interactive Dashboard

[Launch the Football Scouting Explorer](https://1suks.github.io/predicting-the-next-breakout-star/interactive_scouting_explorer.html)

Explore predicted player performance, breakout probabilities, and composite scouting rankings across Europe's top five football leagues.
[![Interactive Football Scouting Dashboard](dashboard_preview.png)](https://1suks.github.io/predicting-the-next-breakout-star/interactive_scouting_explorer.html)

*Click the image above to explore the live scouting dashboard.*

*Click the image above to explore the live scouting dashboard.*

##  Project Overview

Identifying emerging football talent before players reach their peak performance is one of the most challenging aspects of modern football recruitment.

As a collegiate football player with a background in Economics and Data Science, I developed this project to investigate how machine learning can complement traditional scouting and support evidence-based recruitment decisions.

This project develops an end-to-end predictive framework using historical player statistics, performance trends, and explainable artificial intelligence.

##  Research Objectives

- Predict next-season goals and assists per 90 minutes.
- Identify players with the potential for a breakout season.
- Examine the factors associated with future player performance.
- Develop a composite scouting score for talent identification.
- Build an interactive dashboard to support scouting decisions.

##  Dataset

The analysis focuses on Europe's top five football leagues:

- English Premier League
- Spanish La Liga
- German Bundesliga
- Italian Serie A
- French Ligue 1

| Dataset Stage | Observations |
|---|---:|
| Original dataset | 92,170 |
| Aggregated player-season records | 25,712 |
| Attacking player records | 7,595 |
| Feature-engineered dataset | 4,844 |
| Regression observations | 2,932 |
| Classification observations | 1,270 |
| Future prediction candidates | 592 |

The predictive models use 47 input features, including player age, playing time, attacking output, expected goals, expected assists, progressive actions, and historical performance trends.

##  Methodology

The project follows a complete machine learning workflow:

1. Data collection and cleaning
2. Player-season aggregation
3. Exploratory data analysis
4. Feature engineering
5. Target variable construction
6. Chronological train-validation-test splitting
7. Regression and classification modeling
8. Hyperparameter optimization
9. Classification threshold optimization
10. Out-of-sample model evaluation
11. SHAP explainability
12. Future-season predictions
13. Composite scouting rankings
14. Interactive dashboard development

##  Model Performance
![Model Performance Comparison](model_performance.png)

*Figure 1. Comparison of predictive model performance.*

*Figure 1. Comparison of predictive model performance.*

### Regression: Future Player Performance

The selected XGBoost regression model was evaluated against a persistence baseline using held-out test data.

| Metric | Persistence Baseline | XGBoost |
|---|---:|---:|
| RMSE | 0.2494 | 0.2122 |
| MAE | 0.1878 | 0.1643 |
| R² | 0.0723 | 0.3281 |

The XGBoost model achieved approximately a 14.9% reduction in RMSE relative to the persistence baseline.

### Classification: Breakout Identification

The selected logistic regression classifier achieved the following results on held-out test data.

| Metric | Result |
|---|---:|
| ROC-AUC | 0.6357 |
| Average Precision | 0.1803 |
| Precision | 17.91% |
| Recall | 52.17% |
| F1 Score | 0.2667 |
| Accuracy | 67.00% |

A classification threshold of 0.12 was selected using validation data to prioritize recall.

Although identifying breakout players remains challenging, the model provides a preliminary screening mechanism for discovering potential recruitment candidates.

##  Explainable AI
![SHAP Feature Importance](shap_summary.png)

*Figure 2. SHAP analysis of the factors influencing model predictions.*

*Figure 2. SHAP analysis of the factors influencing model predictions.*

SHAP analysis was used to investigate the factors influencing model predictions.

Important predictive features included:

- Expected attacking contribution
- Goals and assists per 90 minutes
- Finishing efficiency
- Progressive attacking actions
- Changes in historical performance
- Playing time and starting opportunities

These explanations help users understand model predictions rather than relying exclusively on numerical rankings.

Feature importance reflects predictive associations, not necessarily causal relationships.

##  Composite Scouting Framework
### Top 20 Breakout Prospects

![Top 20 Breakout Prospects](top_20_prospects.png)

*Figure 3. Highest-ranked prospects identified by the composite scouting framework.*

*Figure 3. Highest-ranked prospects identified by the composite scouting framework.*

The scouting framework combines multiple predictive signals:

- Predicted future attacking performance
- Predicted performance improvement
- Breakout probability

The resulting composite score provides a structured approach to prioritizing players for further scouting and evaluation.

##  Project Outputs

| File | Description |
|---|---|
| [All Player Predictions](all_player_predictions.csv) | Complete future-season predictions |
| [Final Scouting Report](final_scouting_report.csv) | Composite player rankings |
| [Top 20 Breakout Prospects](top_20_breakout_prospects.csv) | Shortlisted emerging talent |
| [Interactive Dashboard](https://1suks.github.io/predicting-the-next-breakout-star/interactive_scouting_explorer.html) | Public scouting visualization |

##  Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Plotly
- SHAP
- Jupyter Notebook
- Kaggle
- GitHub Pages

##  Limitations

- Football performance is influenced by injuries, tactical systems, coaching decisions, and other factors not fully captured in historical statistics.
- Breakout seasons are relatively rare, creating class imbalance.
- Predictive performance may vary across leagues, positions, and seasons.
- Model predictions should complement rather than replace professional scouting judgment.
- Future-season predictions represent estimates, not guaranteed outcomes.

##  Future Research

Potential extensions include:

- Player market value prediction
- Transfer success prediction
- Position-specific machine learning models
- Injury and availability modeling
- Tactical compatibility analysis
- Integration of event-level and tracking data
- Dynamic scouting dashboards with updated seasonal statistics

## About the Author

**Hope Suka**

Economics and Data Science | Collegiate Football Athlete

Soka University of America

My interests include machine learning, sports analytics, economics, artificial intelligence, and data-driven decision-making.

[GitHub Profile](https://github.com/1Suks)

---

*Combining a passion for football with the analytical power of data science.*
