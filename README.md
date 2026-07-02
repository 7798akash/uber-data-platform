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
