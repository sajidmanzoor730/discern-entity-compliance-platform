# discern-entity-compliance-platform
`Modern registered agent &amp; entity management software - monitors entity status, standing, filing requirements across 50 US jurisdictions - Go, React, TypeScript, Temporal, sqlc, PostgreSQL, GKE - Built for Discern Inc. Full Stack Role`

## Local development precautions

Use non-production entity records and credentials for development. Treat jurisdiction-specific filing rules as inputs requiring independent validation; do not infer legal compliance from a successful application build.

**How to verify:** A review fixture should identify the jurisdiction, reference source, effective date and the expected determination. Use a separate “unknown” result for missing or conflicting evidence rather than mapping it to compliant or non-compliant.
