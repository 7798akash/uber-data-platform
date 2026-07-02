# 🚖 Uber Data Engineering Platform

## 📌 Project Overview

This project demonstrates an end-to-end Data Engineering pipeline built using modern cloud data engineering tools and Medallion Architecture.

The pipeline ingests Uber trip datasets into Databricks using PySpark, transforms the data through Bronze, Silver, and Gold layers using dbt, and orchestrates the complete workflow using Apache Airflow running on Docker.

The project follows enterprise-level best practices including:

- Medallion Architecture
- Modular dbt models
- Apache Airflow orchestration
- Data Quality Testing
- Dockerized deployment
- Databricks Unity Catalog
- Git Version Control

---

# 🏗️ Architecture

```

Source CSV Files
        │
        ▼
Databricks (PySpark)
        │
        ▼
Bronze Layer
        │
        ▼
Airflow DAG-1
Bronze → Silver
        │
        ▼
Silver Layer (dbt)
        │
        ▼
Airflow DAG-2
Silver → Gold
        │
        ▼
Gold Layer
        │
        ▼
Airflow DAG-3
Data Quality
        │
        ▼
Master Pipeline DAG

```

---

# ⚙️ Tech Stack

| Technology | Usage |
|------------|-------|
| Python | Programming |
| PySpark | Data Processing |
| Databricks | Data Engineering Platform |
| Delta Lake | Storage Layer |
| dbt | Data Transformation |
| Apache Airflow | Workflow Orchestration |
| Docker | Containerization |
| SQL | Data Analysis |
| Git & GitHub | Version Control |

---
# 📁 Project Structure

```text
uber-data-platform/
│
├── airflow/
│   ├── dags/
│   │   ├── dag_bronze_to_silver.py
│   │   ├── dag_silver_to_gold.py
│   │   ├── dag_data_quality.py
│   │   └── master_pipeline.py
│   │
│   ├── Dockerfile
│   ├── docker-compose.yaml
│   └── requirements.txt
│
├── dbt/
│   └── uber_data_platform/
│       ├── models/
│       │   ├── staging/
│       │   ├── dimensions/
│       │   └── facts/
│       │
│       ├── macros/
│       ├── tests/
│       ├── snapshots/
│       ├── seeds/
│       └── dbt_project.yml
│
├── screenshots/
│
├── architecture/
│
├── notebooks/
│
├── README.md
└── .gitignore
```

---

# 🏛️ Medallion Architecture

The project follows the Medallion Architecture.

### Bronze Layer

- Raw data ingestion
- Stores source data without business transformations
- Built using Databricks and Delta Tables

---

### Silver Layer

- Data cleansing
- Standardization
- Data type conversion
- Null handling
- Business-ready staging tables

Implemented using dbt.

---

### Gold Layer

Business-ready analytical tables.

Contains:

- Dimension Tables
- Fact Tables

Optimized for reporting and analytics.

---
