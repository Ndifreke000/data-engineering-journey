# 08. Graph theory with NetworkX

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

Nodes, edges, directed and weighted graphs, degree. Practise: a graph from 1,000 transactions

- 🎥 Search YouTube: [NetworkX tutorial for beginners](https://www.youtube.com/results?search_query=NetworkX%20tutorial%20for%20beginners%20graph%20analysis%20Python)
- 📄 [Exploring and Analyzing Network Data with Python](https://programminghistorian.org/en/lessons/exploring-and-analyzing-network-data-with-python)
- 📄 [Social Network Analysis in Python, DataCamp](https://www.datacamp.com/tutorial/social-network-analysis-python)

### Session 2

Centrality: degree, betweenness, closeness, PageRank. Practise: rank accounts by each

- 🎥 Search YouTube: [Graph Data Science demo for fraud analysis, Neo4j](https://www.youtube.com/results?search_query=Neo4j%20Graph%20Data%20Science%20demo%20fraud%20analysis)
- 📄 [NetworkX algorithms](https://networkx.org/documentation/stable/reference/algorithms/index.html)
- 📄 [Graph Analysis with NetworkX notebooks](https://github.com/KangboLu/Graph-Analysis-with-NetworkX)

### Session 3

Components, Louvain communities, shortest paths, cycles. Practise: find all cycles of length 4 or less

- 🎥 Search YouTube: [Neo4j Graph Data Science for Fraud Detection](https://www.youtube.com/results?search_query=Neo4j%20Graph%20Data%20Science%20for%20Fraud%20Detection)
- 📄 [Louvain communities](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.community.louvain.louvain_communities.html)
- 📄 [Cycles](https://networkx.org/documentation/stable/reference/algorithms/cycles.html)

## Linux setup

```bash
source ~/de-env/bin/activate
pip install networkx matplotlib xgboost scikit-learn shap neo4j graphdatascience
```

## Module project: Graph exploration report

- [ ] Pull one day from BigQuery and build a directed graph weighted by amount
- [ ] Top 20 accounts by PageRank and by betweenness
- [ ] Louvain communities with the laundering rate in each
- [ ] Every cycle of length 4 or less, and how many are labelled laundering

**Done when:** The notebook ends with 4 plain-English findings, each backed by a number

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
