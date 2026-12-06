# 05. Airflow

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

DAGs, tasks, operators, the scheduler, the UI. Practise: a hello-world DAG

- 🎥 [Airflow Tutorial for Beginners, Full Course in 2 Hours, coder2j (first hour)](https://www.youtube.com/watch?v=K9AnJ9_ZAXE)
- 📄 [Airflow core concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html)

### Session 2

Airflow in Docker, retries, scheduling, backfills, connections. Practise: a DAG that loads one day of data

- 🎥 [Same video, second hour (Airflow 2; check Airflow 3 notes)](https://www.youtube.com/watch?v=K9AnJ9_ZAXE)
- 📄 [Running Airflow in Docker](https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html)
- 📄 [Release notes](https://airflow.apache.org/docs/apache-airflow/stable/release_notes.html)

### Session 3

Running dbt from Airflow. Practise: a load task then a dbt task

- 🎥 Search YouTube: [Code along: build an ELT Pipeline in 1 Hour, jayzern](https://www.youtube.com/results?search_query=jayzern%20Code%20along%20build%20an%20ELT%20Pipeline%20in%201%20Hour%20dbt%20Snowflake%20Airflow)
- 📄 [Astronomer Cosmos](https://astronomer.github.io/astronomer-cosmos/)

## Linux setup

```bash
mkdir -p ~/airflow-lab && cd ~/airflow-lab
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/stable/docker-compose.yaml'
mkdir -p ./dags ./logs ./plugins ./config
echo -e "AIRFLOW_UID=$(id -u)" > .env
docker compose up airflow-init
docker compose up -d   # UI at http://localhost:8080
```

## Module project: Daily ELT pipeline

- [ ] Split HI-Small into one file per day to simulate daily arrivals
- [ ] DAG: load the day, run dbt build, fail if any test fails
- [ ] Retries, an on-failure alert and clear task names
- [ ] Backfill 7 days

**Done when:** The Airflow UI shows 7 green runs, with a screenshot in the README

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
