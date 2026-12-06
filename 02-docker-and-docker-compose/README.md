# 02. Docker and Docker Compose

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

Images, containers, basic commands, debugging. Practise: run Postgres in a container and connect to it

- 🎥 [Docker Tutorial for Beginners, TechWorld with Nana (first half)](https://www.youtube.com/watch?v=3c-iBn73dDE)
- 📄 [Docker: Get started](https://docs.docker.com/get-started/)
- 📄 [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

### Session 2

Dockerfiles, volumes, networks. Practise: write a Dockerfile for your loader

- 🎥 [Same video, second half](https://www.youtube.com/watch?v=3c-iBn73dDE)
- 📄 [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- 📄 [Volumes](https://docs.docker.com/engine/storage/volumes/)

### Session 3

Docker Compose with Postgres and pgAdmin. Practise: one Compose file running both

- 🎥 [Data Engineering Zoomcamp, module 1](https://www.youtube.com/playlist?list=PL3MmuxUbc_hJed7dXYoJw8DoCuVHhGEQb)
- 📄 [Docker Compose](https://docs.docker.com/compose/)
- 📄 [Postgres image](https://hub.docker.com/_/postgres)

## Linux setup

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
docker run hello-world && docker compose version
```

## Module project: Containerised ingestion

- [ ] Compose file with Postgres, pgAdmin and your loader as its own container
- [ ] Loader fills a raw.transactions table from HI-Small
- [ ] Idempotent: running it twice must not duplicate rows
- [ ] Secrets in a .env file that is git-ignored

**Done when:** A fresh clone plus docker compose up produces a fully loaded table

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
