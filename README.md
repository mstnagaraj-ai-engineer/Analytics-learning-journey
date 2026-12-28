# Hi, I'm Nagaraj 👋

**Data & Analytics Engineer · Chennai, India**  
Evolving from low-code BI automation into code-first Data Engineering, Statistics, and ML systems.

[![Scala 3](https://img.shields.io/badge/Scala-3-DC322F?logo=scala&logoColor=white)](#tech-stack)
[![Python](https://img.shields.io/badge/Python-Data%20%26%20ML-3776AB?logo=python&logoColor=white)](#tech-stack)
[![dbt](https://img.shields.io/badge/dbt-Analytics%20Engineering-FF694B?logo=dbt&logoColor=white)](#tech-stack)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](./LICENSE)

After **5+ years** delivering enterprise reporting, data migrations, and automated workflows, I focus on turning brittle, spreadsheet-driven pipelines into reproducible, type-safe, and observable data platforms—bridging business domain rigor with functional engineering practices.

---

## 🔭 Featured Project: Compliance & Anomaly Detection Radar

A three-tier, open-source forensic compliance and anomaly detection platform built around **Scala 3** to automate auditing, detect regulatory breaches, and surface operational anomalies in real time.

| Layer | Responsibility | Key Stack & Guarantees |
| :--- | :--- | :--- |
| **Tier 1: AI Extractor** | Converts unstructured filings (PDF, HTML, JSON/XML) into domain records | Scala 3 case classes, `enum`, opaque types, `Either` errors, checksums, citations, confidence scores |
| **Tier 2: Streaming Pipeline** | Real-time ingestion, policy checks, and anomaly detection | Kafka / Redpanda, FS2 / ZIO Streams / Pekko Streams, sliding-window drift & velocity, typed DLQs |
| **Tier 3: Lakehouse Storage** | Medallion storage (Bronze / Silver / Gold) & regulatory replay | Parquet on MinIO with Apache Iceberg / Delta Lake, schema evolution, time-travel queries |

> **Governance & Guardrails:** Deterministic `Allow / Ask / Deny` policy gates on automated actions, PII detection & tokenization, immutable audit trails, RBAC, and SBOM/dependency scanning under **Apache 2.0**.

---

## 🛠️ Tech Stack

- **Code-First Engineering:** Scala 3, Python (Pandas, vectorized pipelines), SQL, dbt, sbt, Metals
- **Streaming & Lakehouse:** Kafka / Redpanda, FS2 / ZIO Streams, Parquet, Apache Iceberg / Delta Lake, MinIO
- **BI & Automation Roots:** Power Query (M), Power BI, Power Automate, Tableau Prep/Creator, Excel VBA, Dataiku
- **Quality & Observability:** ScalaCheck (property-based testing), Scalafmt / Scalafix, OpenTelemetry, Prometheus, Docker Compose

---

## 🌱 Current Focus

- Refactoring legacy Power Query (M) transformation workflows into idiomatic, vectorized Python/Pandas and dbt models.
- Deepening applied statistics, anomaly detection, and functional Scala 3 architecture for production data systems.
