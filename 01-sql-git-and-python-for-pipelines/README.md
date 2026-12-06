# 01. SQL, Git and Python for pipelines

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

CTEs, subqueries, temp tables. Practise: 10 DataLemur medium SQL problems

- 🎥 Search YouTube: [Advanced SQL Tutorial (CTE), Alex the Analyst](https://www.youtube.com/results?search_query=Alex%20the%20Analyst%20Advanced%20SQL%20Tutorial%20CTE)
- 📄 [PostgreSQL: advanced features](https://www.postgresql.org/docs/current/tutorial-advanced.html)

### Session 2

Window functions (ROW_NUMBER, RANK, LAG, LEAD, running totals) and query plans. Practise: 10 window function problems

- 🎥 Search YouTube: [SQL Window Functions playlist, Data with Baraa](https://www.youtube.com/results?search_query=Data%20with%20Baraa%20SQL%20Window%20Functions)
- 📄 [PostgreSQL window functions](https://www.postgresql.org/docs/current/tutorial-window.html)
- 📄 [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)

### Session 3

Git branches and pull requests; Python reading a big CSV in chunks. Practise: push a repo with a chunked loader

- 🎥 [Git and GitHub for Beginners, freeCodeCamp](https://www.youtube.com/watch?v=RGOj5yH7evk)
- 📄 [Pro Git book, chapters 1 to 3](https://git-scm.com/book/en/v2)
- 📄 [pandas: reading in chunks](https://pandas.pydata.org/docs/user_guide/io.html#iterating-through-files-chunk-by-chunk)
- 📄 [DuckDB docs](https://duckdb.org/docs/)

## Linux setup

```bash
sudo apt update && sudo apt install -y git python3-venv python3-pip postgresql-client
git config --global user.name "Ndifreke Ekanem"
python3 -m venv ~/de-env && source ~/de-env/bin/activate
pip install duckdb pandas jupyterlab kaggle
mkdir -p ~/.kaggle && mv ~/Downloads/kaggle.json ~/.kaggle/ && chmod 600 ~/.kaggle/kaggle.json
kaggle datasets download -d ealtman2019/ibm-transactions-for-anti-money-laundering-aml --unzip -p ~/data/ibm-aml
```

## Module project: Transaction Explorer

- [ ] Download HI-Small and load it into DuckDB with your Python loader
- [ ] Write 15 SQL queries: daily volume, top 20 senders, running balance per account, payment formats by currency
- [ ] Use window functions to find accounts sending to more than 10 receivers in one day (fan-out)
- [ ] Find round trips: A pays B, B pays A back within 24 hours
- [ ] Compare the laundering rate of flagged accounts against the overall rate

**Done when:** The repo has loader.py, queries.sql, results in the README and a clean commit history

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
