# 11. Graph features plus machine learning

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

Gradient boosting and XGBoost. Practise: a baseline on transaction columns only

- 🎥 [XGBoost Part 1, StatQuest](https://www.youtube.com/watch?v=OtD8wVaFm6E)
- 📄 [XGBoost Python docs](https://xgboost.readthedocs.io/en/stable/python/)

### Session 2

Extreme imbalance (about 0.1% laundering): PR-AUC, precision at top k, time-based splits. Practise: evaluate the baseline properly

- 🎥 [ROC and AUC, Clearly Explained, StatQuest](https://www.youtube.com/watch?v=4jRBRDbJemM)
- 📄 [Precision-recall, scikit-learn](https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html)

### Session 3

Explaining predictions with SHAP. Practise: explain the top 5 alerts

- 🎥 Search YouTube: [SHAP and Shapley values, Kaggle 30 Days of ML day 18, 1littlecoder](https://www.youtube.com/results?search_query=1littlecoder%20Kaggle%2030%20Days%20of%20ML%20Day%2018%20SHAP%20Shapley%20values)
- 📄 [Explainable AI with Shapley values, SHAP docs](https://shap.readthedocs.io/en/latest/example_notebooks/overviews/An%20introduction%20to%20explainable%20AI%20with%20Shapley%20values.html)

## Module project: Does the graph help?

- [ ] Export graph features from Neo4j: PageRank, community size and laundering rate, degrees, cycle membership
- [ ] Train the baseline and a graph-feature model on the same time-based split
- [ ] Report PR-AUC and precision at the top 100 alerts for both
- [ ] SHAP explanations for the 5 highest-scoring alerts

**Done when:** One chart shows the gain from graph features, with a sentence explaining it

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
