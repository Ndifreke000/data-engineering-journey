# 09. Neo4j and Cypher

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

Property graphs, nodes, relationships, basic Cypher (MATCH, CREATE, MERGE). Practise: GraphAcademy Neo4j Fundamentals

- 🎥 [Neo4j tutorial for beginners, Cypher episode (2025), Neo4j](https://www.youtube.com/watch?v=TfojDtTfzcc)
- 📄 [Neo4j GraphAcademy](https://graphacademy.neo4j.com/)
- 📄 [Cypher manual](https://neo4j.com/docs/cypher-manual/current/)

### Session 2

Graph modelling, importing CSV, indexes and constraints. Practise: LOAD CSV for accounts and transactions

- 🎥 Search YouTube: [Neo4j Graph Database and Cypher, Traversy Media](https://www.youtube.com/results?search_query=Traversy%20Media%20Neo4j%20Graph%20Database%20Cypher)
- 📄 [LOAD CSV](https://neo4j.com/docs/cypher-manual/current/clauses/load-csv/)
- 📄 [Indexes](https://neo4j.com/docs/cypher-manual/current/indexes/)

### Session 3

Graph Data Science: projections, PageRank, Louvain, write-back. Practise: run Louvain and save community IDs

- 🎥 Search YouTube: [Neo4j Graph Data Science Louvain and PageRank](https://www.youtube.com/results?search_query=Neo4j%20Graph%20Data%20Science%20Louvain%20PageRank%20tutorial)
- 📄 [GDS manual](https://neo4j.com/docs/graph-data-science/current/)
- 📄 [Fraud detection with Neo4j GDS, part 1](https://neo4j.com/blog/developer/exploring-fraud-detection-neo4j-graph-data-science-part-1/)

## Linux setup

```bash
docker run -d --name neo4j \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/choose-a-password \
  -e NEO4J_PLUGINS='["graph-data-science"]' \
  -v $HOME/neo4j/data:/data \
  neo4j:5
# browser at http://localhost:7474
```

## Module project: The transaction graph

- [ ] Load HI-Small into Neo4j: Account nodes and SENT relationships with amount and time
- [ ] Add constraints and indexes, and time one query before and after
- [ ] Write 10 investigator queries, such as every account within 3 hops
- [ ] Run PageRank and Louvain in GDS and write the results back
- [ ] Take the free Neo4j Certified Professional exam (graphacademy.neo4j.com)

**Done when:** The queries are in your repo and the certificate is on LinkedIn

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
