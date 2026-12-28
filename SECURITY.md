# Security Policy

## Architectural Isolation
- **Code vs. Data Separation:** Repository code contains no credentials, tokens, endpoints, or raw enterprise records.
- **Deployment Perimeter:** Enterprise consumers compile and run pipelines within their own VPC/private infrastructure and supply their own secret managers.
- **Auditability:** Detection rules, policy gates, and schema contracts are versioned in source control for independent review.

## Reporting a Vulnerability
Please report security issues privately rather than opening a public issue with exploit details. Include:
- Affected module or commit reference
- Reproduction steps or threat scenario
- Impact assessment (data exposure, policy bypass, supply chain)
