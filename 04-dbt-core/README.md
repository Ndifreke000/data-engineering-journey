# 04. dbt Core

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

What dbt does, project structure, models, ref(). Practise: install dbt-postgres and run a first model

- 🎥 Search YouTube: [dbt Crash Course For Beginners (dbt Core), Jie Jenn](https://www.youtube.com/results?search_query=Jie%20Jenn%20dbt%20Crash%20Course%20For%20Beginners%20dbt%20Core)
- 📄 [dbt Core quickstart](https://docs.getdbt.com/guides/manual-install)

### Session 2

Sources, staging vs marts, materializations, incremental models. Practise: make the fact table incremental

- 🎥 [Data Engineering Zoomcamp, module 4](https://www.youtube.com/playlist?list=PL3MmuxUbc_hJed7dXYoJw8DoCuVHhGEQb)
- 📄 [Incremental models](https://docs.getdbt.com/docs/build/incremental-models)
- 📄 [Materializations](https://docs.getdbt.com/docs/build/materializations)

### Session 3

Tests, docs, seeds, macros and dbt_utils. Practise: add tests to every model

- 🎥 Search YouTube: [End-to-End Modern Data Engineering with DBT and BigQuery, CodeWithYu](https://www.youtube.com/results?search_query=CodeWithYu%20End-to-End%20Modern%20Data%20Engineering%20with%20DBT%20and%20BigQuery)
- 📄 [Data tests](https://docs.getdbt.com/docs/build/data-tests)
- 📄 [dbt docs command](https://docs.getdbt.com/reference/commands/cmd-docs)

## Linux setup

```bash
source ~/de-env/bin/activate
pip install dbt-postgres
dbt --version
```

## Module project: The warehouse in dbt

- [ ] Rebuild the week 3 star schema as staging, intermediate and mart models
- [ ] At least 20 tests: unique, not_null, relationships, accepted_values
- [ ] One incremental fact table and one snapshot on accounts
- [ ] Generate the docs site and screenshot the lineage graph for your README

**Done when:** dbt build runs green from a clean database

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
