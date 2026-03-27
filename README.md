# From Northwestern MSPA (2015) to Modern Data Science

A self-directed curriculum bridging 2015-era SAS/R analytics training to modern data engineering, MLOps, and AI — built and run on a 10-node Raspberry Pi 5 Kubernetes cluster.

## What This Project Is

After completing Northwestern's MS in Predictive Analytics (2015), I spent years in analytics leadership roles. This project is my attempt to create a hands-on technical lab and guide for others, rebuilding skills from the ground up with modern tools while leveraging the statistical foundations from MSPA.

## Technology Mapping

| MSPA 2015 | Modern 2026 | Lab |
|-----------|-------------|-----|
| SAS Data Steps | Python Pandas/Polars | 1 |
| SAS Libraries / PROC SQL | PostgreSQL + dbt | 2, 4 |
| File Storage | MinIO (S3-compatible) | 3 |
| Scheduled SAS Programs | Apache Airflow | 5 |
| Excel Model Tracking | MLflow | 6 |
| SAS Enterprise Miner | Scikit-learn Pipelines + AutoML | 7 |
| N/A | pgvector + Semantic Search | 8 |
| N/A | RAG (Retrieval Augmented Generation) | 9 |
| N/A | LLM Fine-tuning (LoRA) | 10 |
| SAS/Graph, R Shiny | Streamlit Dashboards | 11 |
| Final Project | Kaggle Competition Pipeline | 12 |

## Infrastructure

**Cluster:** 10-node Raspberry Pi 5 (4GB), K3s Kubernetes
- 3 control plane nodes
- 3 storage nodes (NVMe SSDs, PoE-powered)
- 4 worker nodes

**Deployed Services:** PostgreSQL (Zalando operator), MinIO, JupyterHub, Airflow, MLflow, Prometheus/Grafana, Streamlit, Longhorn distributed storage

## Repository Structure
├── docs/               # Lab guide, council charter, runbooks
├── infrastructure/     # K8s manifests, Ansible playbooks, Helm values
├── labs/               # Lab-by-lab code, notebooks, and READMEs
├── dbt/                # dbt transformation project
├── airflow/            # Airflow DAGs
├── streamlit/          # Dashboard applications
└── finops/             # Cluster cost tracking
## Progress

| Phase | Labs | Status |
|-------|------|--------|
| Infrastructure & Python Foundations | 1–3 | In Progress |
| Data Engineering (dbt + Airflow) | 4–5 | Planned |
| MLOps (MLflow + Pipelines) | 6–7 | Planned |
| LLM & AI (pgvector + RAG + LoRA) | 8–10 | Planned |
| Portfolio & Integration | 11–12 | Planned |

## About

**Author:** Jason Snyder  
**Background:** Northwestern MSPA 2015, Director of Capacity Engineering  
**GitHub:** [@Analytics-JDS](https://github.com/Analytics-JDS)
