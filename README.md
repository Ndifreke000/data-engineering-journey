# Data Engineering Journey

My learning log as I build toward data engineering, graph analytics and financial crime detection. Each module has notes, exercises, an assessment and a project milestone. A module is marked passed only after I score **70% or more** on its assessment.

The finished system lives in the companion repo: **[aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)**.

## Progress

| # | Module | Status | Score | Passed on |
| --- | --- | --- | --- | --- |
| 01 | [SQL, Git and Python for pipelines](01-sql-git-and-python-for-pipelines/) | ⬜ Not started | | |
| 02 | [Docker and Docker Compose](02-docker-and-docker-compose/) | ⬜ Not started | | |
| 03 | [Data modelling](03-data-modelling/) | ⬜ Not started | | |
| 04 | [dbt Core](04-dbt-core/) | ⬜ Not started | | |
| 05 | [Airflow](05-airflow/) | ⬜ Not started | | |
| 06 | [Google Cloud and BigQuery](06-google-cloud-and-bigquery/) | ⬜ Not started | | |
| 07 | [Data quality and CI](07-data-quality-and-ci/) | ⬜ Not started | | |
| 08 | [Graph theory with NetworkX](08-graph-theory-with-networkx/) | ⬜ Not started | | |
| 09 | [Neo4j and Cypher](09-neo4j-and-cypher/) | ⬜ Not started | | |
| 10 | [Money laundering typologies](10-money-laundering-typologies/) | ⬜ Not started | | |
| 11 | [Graph features plus machine learning](11-graph-features-plus-machine-learning/) | ⬜ Not started | | |
| 12 | [Final capstone](12-final-capstone/) | ⬜ Not started | | |

**Legend:** ⬜ Not started · 🟨 In progress · ✅ Passed

## How assessments work

- Each assessment is mostly practical: code I write and run against the dataset (SQL, Python, dbt, Airflow, Cypher), plus a few short concept questions.
- Questions are generated fresh for each attempt and graded with Claude (an AI assistant), which runs my code to check the results.
- Pass mark: **70%**. Below that, I review and retake before moving on.
- On a pass, the questions, my answers, the score and marking notes are committed to that module's `assessment/` folder, and this table is updated.

## Dataset

All modules use the [IBM Transactions for Anti-Money Laundering](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml) dataset (HI-Small): fully synthetic bank transactions with a small share labelled as laundering. Raw data is not committed; see each module's Linux setup for the download command.

## Structure

```
NN-module-name/
├── README.md      # what the module covers, resources, project tasks
├── notes.md       # my notes
├── exercises/     # practice code
└── assessment/    # questions, answers, result
```

## Tools

SQL · Python · Git · Docker · dbt · Airflow · Google Cloud (BigQuery, Cloud Storage) · Terraform · Great Expectations / Soda · GitHub Actions · NetworkX · Neo4j and Cypher · XGBoost · SHAP

Everything runs on Linux (Ubuntu-based).
