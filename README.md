# Is-AI-okay-in-academics

- The repo contains analysis of the survey Is AI okay in Academics?
- We decided to fit decision tree regressors to get more intuitions on the results.
- The trees we fitted might be weak in performance, but our goal here is to fit a model that have good intepretability
- We'll only fit trees that has max depth of 3 and minimum samples leaf of at least 10 (to regularize overfitting)
- The random forests are tuned (hyperparameters) and fitted to exract feature importance
- Because of the survey structuring of the dataset, we melted the items associated with a single question and encoded them as a categorical attribute. This manipulation would cause duplications in identifier variables, potentially causing imbalance and bias toward those replicated identifiers.
- The analysis was done on per survey question based, all categorical attributes were one-hot encoded, and the regressor predicts score value on the scale of 1 to 7 corresponding to how much respondents agree or disagree.
- It is possible that the respondents get more fatigued as the survey goes on, introducing more variance. This may be reflected in the worsening performance of our model across successive questions. 
