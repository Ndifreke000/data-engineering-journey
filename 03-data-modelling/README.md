# 03. Data modelling

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

Why warehouses use dimensional models; OLTP vs OLAP. Practise: list the questions an AML team asks

- 🎥 [Master Dimensional Modeling, Lesson 01, Bryan Cafferky](https://www.youtube.com/watch?v=CZM__QtHCB0)
- 📄 [Kimball dimensional modeling techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)

### Session 2

Facts, dimensions, grain, surrogate keys, star vs snowflake, the bus matrix. Practise: write the grain statement

- 🎥 Search YouTube: [Dimensional Modeling: The Heart of the Data Warehouse, Bryan Cafferky](https://www.youtube.com/results?search_query=Bryan%20Cafferky%20Dimensional%20Modeling%20The%20Heart%20of%20the%20Data%20Warehouse)
- 📄 [Kimball: four-step design process](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)

### Session 3

Slowly changing dimensions, Types 1, 2 and 3. Practise: decide which account attributes need history

- 🎥 Search YouTube: [Understand Slowly Changing Dimensions, Bryan Cafferky](https://www.youtube.com/results?search_query=Bryan%20Cafferky%20Understand%20Slowly%20Changing%20Dimensions)
- 📄 [dbt snapshots](https://docs.getdbt.com/docs/build/snapshots)

## Module project: AML warehouse design

- [ ] Bus matrix and a one-line grain statement: one row per transaction
- [ ] Diagram on dbdiagram.io: fact_transactions with account, bank, date, currency and payment format dimensions
- [ ] Write the DDL and populate the tables from raw.transactions with plain SQL

**Done when:** One query answers "laundering amount by payment format by month" from the star schema alone

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
