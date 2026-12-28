Hi, I'm Nagaraj 👋
I'm a Data & Analytics Engineer based in Chennai, India, evolving from low-code BI automation (Power Query, SQL, Power BI, Power Automate) into code-first Data Engineering, Statistics, and ML systems built with Scala 3, Python, and dbt.

After 5+ years delivering enterprise reporting, data migrations, and automated workflows, I focus on turning brittle, spreadsheet-driven pipelines into reproducible, type-safe, and observable data platforms—bridging business domain rigor with functional engineering practices.

🔭 Featured Open-Source Project: Compliance & Anomaly Detection Radar (Scala 3)
A three-tier, open-source forensic compliance and anomaly detection platform designed to automate auditing, detect regulatory breaches, and surface operational anomalies in real time:

Tier 1 — AI Extractor Service: Converts unstructured filings (PDF, HTML, JSON/XML) into strongly typed Scala 3 domain records (case classes, enums, opaque types, and Either-based error handling) with document checksums, citations, and extraction confidence tracking.

Tier 2 — Real-Time Streaming Pipeline: Kafka/Redpanda-compatible ingestion feeding functional streaming (FS2 / ZIO Streams / Akka-Pekko Streams) for deterministic policy-as-code checks, sliding-window velocity & drift anomaly detection, and typed dead-letter queues (DLQs).

Tier 3 — Lakehouse Storage Layer: Parquet backed by Apache Iceberg / Delta Lake (Medallion: Bronze / Silver / Gold) on S3-compatible storage (MinIO) with schema evolution and time-travel queries for regulatory replay.

Governance & Guardrails: Deterministic Allow / Ask / Deny policy gate around automated actions, PII detection/tokenization, immutable audit trails, RBAC, and SBOM/dependency scanning (Apache 2.0).

🛠️ Tech Stack & Tooling
Code-First Engineering: Scala 3, Python (Pandas, vectorized pipelines), SQL, dbt, sbt, Metals

Streaming & Lakehouse: Kafka / Redpanda, FS2 / ZIO Streams, Parquet, Apache Iceberg / Delta Lake, MinIO

BI & Automation Roots: Power Query (M), Power BI, Power Automate, Tableau Prep/Creator, Excel VBA, Dataiku

Quality & Observability: ScalaCheck (property-based testing), Scalafmt/Scalafix, OpenTelemetry, Prometheus, Docker Compose

🌱 Current Focus
Refactoring legacy Power Query (M) transformation workflows into idiomatic, vectorized Python/Pandas and dbt models.

Deepening applied statistics, anomaly detection, and functional Scala 3 architecture for production data systems.
