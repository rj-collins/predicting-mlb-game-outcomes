# Predicting MLB Game Outcomes After Six Innings

## By: Ruby Collins and Nicholas Degnan

### Background

In baseball, a quality start is a statistic that occurs when the starting pitcher pitches at least six innings while allowing three or fewer earned runs. This type of start puts the team in a competitive position entering the final stretch of the game by keeping the opponent’s score low. This project will explore other metrics, offensively and defensively, that set teams up for success after the first six innings of a game. Using these insights, we’ll create a model to predict the outcome of games after six innings. We will compare this to a score-based model to see if underlying statistics provide more predictive value than score alone.

### Research Question

Do underlying in-game statistics provide more predictive value than score alone does in predicting the outcomes of MLB games after six innings?

### Hypothesis

In-game and underlying team statistics will provide more predictive value than the game score alone in predicting the outcomes of MLB games after six innings.

### Predictions

Statistics beyond the score will be especially valuable in predicting game outcomes in circumstances where there is not a drastic score difference between teams. For example, if a game is 10-0 after six innings, the underlying statistics likely would not add value to outcome prediction because winning outcome is already very high based on score alone. However, if a game is tied, statistics beyond score will be needed to assess and predict the outcome. Statistics like quality starts, on base percentage, and late inning averages could be influential in the predictive model.

## Code Information

All existing code for this project can be found on the GitHub repository. The code is broken up into six notebooks, which are described below:

1. **`mlb_initial_proposal_artifacts.ipynb` - Author: Nicholas Degnan**

   This notebook contains the initial exploratory data analysis conducted on just 2025 data. It contains a k-means model, creation of a win-rate lookup table by run differential, and a logistic regression model. These particular outputs are not referenced in the report, but are used as a foundation to be recreated with the training data in the polished exploratory data analysis. Instructions for running the notebook are provided.

2. **`mlb_data_processing.ipynb` - Author: Nicholas Degnan**

   This notebook contains the processing done to obtain the `23_24_25games_processed` dataset that was used for this project. Data is taken from Retrosheet play-by-play and team specific data and turned into a data frame representing one row per game, where each row represents the state of the game after six innings are complete. All instructions for data processing, filtering, and feature creation, are listed step by step at the beginning of the notebook.

3. **`mlb_polished_eda.ipynb` - Author: Ruby Collins**

   This notebook contains the polished exploratory data analysis. It is broken up into five sections: data description, relationships with the target, relationships among predictors, latent structure, and comparison curves for exploratory models. All exploratory data analysis was done on the training data from the 2023 and 2024 seasons. The initial EDA from the `mlb_initial_proposal_artifacts` file is recreated using the training data. Reproducibility instructions are included.

4. **`mlb_kmeans_unsupervised_models.ipynb` - Author: Nicholas Degnan**

   This notebook contains the code for the unsupervised modeling attempted which was k-means clustering. This includes models at k=3, k=4, k=5, k=7, and k=10 for score-only, all 19 KPIs, and select KPIs, respectively. All reproducibility information is provided.

5. **`mlb_baseline_models.ipynb` - Author: Nicholas Degnan**

   This notebook contains the code for the supervised modeling performed. This included logistic regression and random forest modeling for score-only and all 19 KPIs, respectively. Each model is set up, trained, tested, and visualized. Instructions for readability and reproducibility are provided.

6. **`mlb_diagnostics_and_tuning.ipynb` - Author: Nicholas Degnan**

   This notebook checks assumptions and settings behind baseline models. This includes linearity in log-odds, calibration, out-of-bag error, and tree depth and minimum leaf size. It also examines model performance across each individual run differential. Reproducibility instructions are included.

All notebooks were tested by a user separate from the author and reproducibility was confirmed. As mentioned, each notebook contains clear instructions and descriptions of the language used. All code for this project was completed using Python.
