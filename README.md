# E-Commerce_Pipeline

# 🛴 UrbanMove: Scalable Cloud-Native ELT Pipeline

## 🌟 Project Overview

This repository documents the development of a production-grade, end-to-end Data Engineering pipeline for **UrbanMove**, a simulated high-growth electric scooter and ride-sharing startup. The project is designed to transition the organization from relying on scattered flat files (CSVs) to a structured, scalable cloud data warehouse.

This pipeline adheres strictly to the **ELT (Extract, Load, Transform)** paradigm, utilizing modern best practices including containerization, advanced data modeling (Dimensional Modeling), and robust orchestration to ensure data quality and reliability.

---

## 🎯 Key Skills Demonstrated (The 2026 Stack)

This project is structured in three phases to demonstrate proficiency across the most in-demand Data Engineering skills in the North American market:

| Skill Focus | Phase | Core Technologies |
| :--- | :--- | :--- |
| **Foundational DE** | Phase 1 (Bootstrapper) | Python, SQL (Postgres), Docker, Data Quality & Validation |
| **Cloud & Orchestration** | Phase 2 (Scaler) | AWS/GCP Storage (S3/GCS), Apache Airflow, Data Warehouse (Snowflake/BigQuery), dbt (Data Modeling) |
| **Real-Time & Big Data** | Phase 3 (Architect) | Apache Kafka, Apache Spark, Terraform (IaC), Stream Processing |

---

## 🟢 Phase 1: Local Setup & Ingestion (In Progress)

The initial phase focuses on establishing a local, containerized environment for robust data ingestion and validation, simulating the transition from messy data sources to a controlled data lake environment.

### Deliverables & Goals

1.  **Data Generator:** Python script to generate high-volume, realistic ride data (`trips_data.csv`), intentionally including edge cases (e.g., negative distance, nulls) for error handling tests.
2.  **Containerized Environment:** `docker-compose.yml` for isolated Postgres/pgAdmin setup.
3.  **Defensive Ingestion:** Python script implementing **defensive loading logic** (chunking, type checking, and routing bad records to a dedicated `_quarantine` table).

## 🚀 Future Scope (Phase 2 & 3)

The pipeline will be extended to the cloud in subsequent phases, introducing advanced complexity needed for large-scale operations:

* **Orchestration:** Using Airflow DAGs to manage dependencies and scheduling.
* **Transformation:** Utilizing dbt (Data Build Tool) to build optimized analytical data models (Star Schema) directly within the cloud data warehouse.
* **Streaming:** Implementing a real-time data ingestion path using Kafka and Spark for live geospatial analytics.
