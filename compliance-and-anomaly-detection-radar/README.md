
# Analytics Learning Journey — Compliance & Anomaly Detection Radar

An open-source forensic compliance and anomaly detection radar built with **Scala 3**, **sbt**, and **Metals**, structured around a three-tier architecture:

1. **AI Extractor Service** — Parses unstructured filings into schema-constrained Scala 3 domain records with typed errors and provenance metadata.
2. **Real-Time Streaming Pipeline** — Evaluates live streams against deterministic policy gates (Allow / Ask / Deny) and anomaly signals, with DLQ quarantine.
3. **Lakehouse Storage Layer** — Persists Bronze, Silver, and Gold layers with schema evolution and point-in-time audit replay.

## Security & Data Boundary
- Code and proprietary/sensitive datasets stay strictly separated.
- Public filings are used for development and benchmarking; private enterprise deployments run inside isolated customer perimeters with zero hardcoded secrets.
- See [SECURITY.md](./SECURITY.md) and [docs/project-plan.md](./docs/project-plan.md).
