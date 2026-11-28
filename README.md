# CRA Evidence Kit

Open-source engine that transforms SBOMs and vulnerability data into machine-readable "evidence packs" mapped to Cyber Resilience Act (Annex I) and NIS2 requirements.

## Why

EU software vendors must produce SBOMs and demonstrate CRA compliance to customers and regulators; today this is done manually and is not verifiable. CRA reporting obligations are already active ahead of full compliance in December 2027.

## What (planned)

- SBOM ingestion and component normalization (SPDX 3.0.1+, CycloneDX 1.6+)
- CRA Annex I and NIS2 requirement mapping
- Machine-readable evidence pack generation (structured JSON and verifiable reports)
- Reproducible local risk scoring with open, compact statistical/analytical models - no external cloud dependencies
- CLI, reusable core library, CI/n8n integrations, accessible (WCAG) web viewer

## Standards

SPDX, CycloneDX, CSAF, OSV, purl - no proprietary formats.

## Status

Project proposal stage. Development starts after the funding decision; no development work is done before the grant period.

## License

Apache-2.0.
