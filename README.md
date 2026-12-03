# ☁️ Cloud Analytics Data Pipeline

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

An end-to-end **batch data pipeline** that ingests raw CSV/JSON files into AWS S3, transforms them with Python and PySpark, validates them, and loads a **Snowflake star schema** for analytics, all orchestrated with **Apache Airflow**.

## 🎯 Problem

Raw operational files arrive in different formats and quality levels. Analysts need a single, trusted, query-ready warehouse layer, and bad records must never reach it.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Raw CSV / JSON files] --> B[(S3 landing zone<br/>raw layer)]
    B --> C[PySpark transforms<br/>clean · standardize · join]
    C --> D[(S3 staged layer)]
    D --> E{Data-quality gates<br/>row counts · nulls · duplicates · business rules}
    E -- pass --> F[(Snowflake curated layer<br/>fact & dimension tables)]
    E -- fail --> G[Alert + quarantine]
    F --> H[BI / analytics queries]
    subgraph Airflow DAG
    B
    C
    D
    E
    F
    end
```

## ⚙️ What I Built

- **Layered storage:** organized data into **raw → staged → curated** layers in S3 so every record is traceable back to its source file.
- **Transformations:** Python and PySpark jobs to clean, standardize types, deduplicate and join multi-source data into analytical datasets.
- **Dimensional model:** fact and dimension tables in **Snowflake** designed for fast, flexible analytics queries.
- **Orchestration:** **Airflow DAGs** with task dependencies, scheduling, retries, logging and failure alerts.
- **Data-quality gates:** row-count, null, duplicate and business-rule validation **before load**, blocking bad records from the warehouse.
- **Repeatability:** parameterized jobs and Git version control for repeatable, environment-specific runs.

## 🧰 Tech Stack

| Layer | Tools |
|-------|-------|
| Ingestion & storage | AWS S3 |
| Processing | Python, PySpark |
| Orchestration | Apache Airflow |
| Warehouse | Snowflake (star schema) |
| Quality | Custom validation checks (counts, nulls, duplicates, rules) |
| Version control | Git / GitHub |

## 💡 Key Takeaways

- Validating data *before* the warehouse load is far cheaper than fixing bad dashboards later.
- Separating raw, staged and curated layers makes reprocessing and debugging straightforward.
- Retries and alerts in Airflow turn a fragile script into a dependable scheduled pipeline.

---

👤 **Sai Gopichand Vadde** · Data Engineer · [LinkedIn](https://www.linkedin.com/in/saigopichandvadde/)
