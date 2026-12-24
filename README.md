# Hello Works Consultants

A self-hosted, AI-assisted recruitment and business automation
platform designed for Indian and international markets.

## Vision

Build an integrated recruitment consultancy appliance that
combines business intelligence, client acquisition, candidate
management, recruitment, finance and compliance.

## Core capabilities

- Market and hiring intelligence.
- Domestic and international client acquisition.
- Candidate registration and discovery.
- AI-assisted candidate matching.
- Applicant tracking and recruitment fulfilment.
- Client and candidate portals.
- Interview and placement management.
- CRM, finance and business reporting.
- Jurisdiction-specific compliance controls.
- Human approval and audit trails.

## Architecture

Hello Works uses n8n as its workflow orchestration engine,
with dedicated business services and a policy enforcement layer.

The proposed technology stack includes:

| Component | Technology |
|---|---|
| Operating system | Debian Linux |
| Appliance platform | Loom |
| Automation | n8n |
| Recruitment | Frappe HR |
| ERP and finance | ERPNext |
| Data services | PostgreSQL, MariaDB |
| AI runtime | Ollama |
| Semantic search | pgvector |
| Document extraction | Apache Tika |
| Compliance engine | Open Policy Agent |

Component selections remain subject to technical,
security and licensing verification.

## Appliance engineering

Hello Works will have its own installation ISO,
using reusable components from the Loom platform.

The operating system is replaceable independently
of business data and configuration.

Planned infrastructure includes:

- Separate mirrored OS and data storage.
- Independent NAS or SAN backup provision.
- Network and application isolation.
- Encrypted backups and disaster recovery.
- Reproducible deployment and monitoring.

## Engineering principles

- Compliance before automation.
- Prefer free and self-hosted software.
- Human accountability for consequential decisions.
- No unauthorised scraping or platform circumvention.
- No autonomous candidate rejection.
- No production personal data in this repository.
- No unnecessary duplication of shared platform code.
- Manual control over AI model selection.

## Development workflow

1. Application R&D on an independent test platform.
2. Verification of software and integration behaviour.
3. Guarded implementation on the development machine.
4. Regression and security testing.
5. Dedicated Hello Works appliance packaging.

## Documentation

- [Project charter](docs/PROJECT-CHARTER.md)
- [Business requirements](docs/BUSINESS-REQUIREMENTS.md)
- [System architecture](docs/SYSTEM-ARCHITECTURE.md)
- [Appliance requirements](docs/APPLIANCE-REQUIREMENTS.md)
- [Global compliance architecture](docs/GLOBAL-COMPLIANCE-ARCHITECTURE.md)
- [Software stack](docs/SOFTWARE-STACK.md)
- [Development roadmap](docs/ROADMAP.md)
- [Development governance](docs/GOVERNANCE.md)

## Project status

Early-stage research and development.

The architecture has been documented and initial n8n
and local AI experiments have been performed.

A production deployment and dedicated Hello Works ISO
are not yet available.

No universal legal compliance or production readiness
is claimed.

## Licensing

The project licence has not yet been selected.

All third-party components remain subject to their
respective licensing and redistribution conditions.
