# 06. Google Cloud and BigQuery

**Status:** ⬜ Not started  
**Assessment score:** not taken yet

## What this module covers

### Session 1

BigQuery basics, the free sandbox, partitioning, clustering, cost control. Practise: query a public dataset

- 🎥 [Data Engineering Zoomcamp, module 3](https://www.youtube.com/playlist?list=PL3MmuxUbc_hJed7dXYoJw8DoCuVHhGEQb)
- 📄 [BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox)
- 📄 [Partitioned tables](https://cloud.google.com/bigquery/docs/partitioned-tables)
- 📄 [Clustered tables](https://cloud.google.com/bigquery/docs/clustered-tables)

### Session 2

Cloud Storage and loading files into BigQuery. Practise: upload and load one day's file

- 🎥 Search YouTube: [How to get started with BigQuery, Google Cloud Tech](https://www.youtube.com/results?search_query=Google%20Cloud%20Tech%20How%20to%20get%20started%20with%20BigQuery)
- 📄 [Loading CSV from Cloud Storage](https://cloud.google.com/bigquery/docs/loading-data-cloud-storage-csv)
- 📄 [Install the gcloud CLI](https://cloud.google.com/sdk/docs/install)

### Session 3

Terraform: infrastructure as code. Practise: create a bucket and dataset with Terraform

- 🎥 [Data Engineering Zoomcamp, module 1 Terraform videos](https://www.youtube.com/playlist?list=PL3MmuxUbc_hJed7dXYoJw8DoCuVHhGEQb)
- 📄 [Terraform: get started with Google Cloud](https://developer.hashicorp.com/terraform/tutorials/gcp-get-started)

## Linux setup

```bash
sudo apt install -y apt-transport-https ca-certificates gnupg curl
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list
sudo apt update && sudo apt install -y google-cloud-cli && gcloud init
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
source ~/de-env/bin/activate && pip install dbt-bigquery
```

## Module project: The pipeline in the cloud

- [ ] Terraform creates the bucket and BigQuery datasets
- [ ] Airflow uploads each day to Cloud Storage and loads it into BigQuery
- [ ] Switch to dbt-bigquery; partition the fact by date, cluster by account
- [ ] Record bytes scanned for one query before and after partitioning

**Done when:** The whole pipeline runs on BigQuery and the README shows the cost comparison

## Folder contents

- `notes.md`: my notes in my own words
- `exercises/`: practice code from each session
- `assessment/`: the questions, my answers and the grade
- The module project itself lives in [aml-intelligence-pipeline](https://github.com/Ndifreke000/aml-intelligence-pipeline)

## What I learned

_Written after passing the assessment._
