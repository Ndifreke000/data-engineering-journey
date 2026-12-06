# 07. Data quality and CI

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

Data quality dimensions, source freshness, custom dbt tests. Practise: add freshness checks

- 🎥 Search YouTube: [Data Quality with Great Expectations, NashKnolX](https://www.youtube.com/results?search_query=NashKnolX%20Data%20Quality%20with%20Great%20Expectations)
- 📄 [dbt source freshness](https://docs.getdbt.com/reference/resource-properties/freshness)
- 📄 [Custom generic tests](https://docs.getdbt.com/best-practices/writing-custom-generic-tests)

### Session 2

A data quality tool. Practise: 5 checks in Great Expectations or Soda

- 🎥 Search YouTube: [Always Know What to Expect From Your Data, Prodramp](https://www.youtube.com/results?search_query=Prodramp%20Always%20Know%20What%20to%20Expect%20From%20Your%20Data%20With%20Great%20Expectations)
- 📄 [Great Expectations docs](https://docs.greatexpectations.io/)
- 📄 [Soda docs](https://docs.soda.io/)

### Session 3

GitHub Actions for CI. Practise: run dbt build on every pull request

- 🎥 [GitHub Actions Tutorial, TechWorld with Nana](https://www.youtube.com/watch?v=R8_veQiYBjI)
- 📄 [GitHub Actions docs](https://docs.github.com/en/actions)

## Linux setup

```bash
source ~/de-env/bin/activate
pip install great_expectations   # or: pip install soda-core-postgres
```

## Module project: Quality gate

- [ ] Checks for freshness, row-count anomalies, null rates and broken links between tables
- [ ] Airflow alerts when any check fails
- [ ] GitHub Actions runs dbt build against a dev dataset on every pull request
- [ ] Break the data three ways (late file, duplicates, nulls) and show each is caught

**Done when:** The README lists each failure you caused and the check that caught it

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
