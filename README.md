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
| Applicant tracking | Dedicated ATS (selection pending) |
| CRM | EspoCRM |
| Internal workforce management | Frappe HR |
| ERP and finance | ERPNext |
| Data services | PostgreSQL, MariaDB |
| AI runtime | Ollama |
| Semantic search | pgvector |
| Document extraction | Apache Tika |
| Compliance engine | Open Policy Agent |

Component selections remain subject to technical,
security and licensing verification.

## Proposed end-to-end workflow

The following architecture covers the complete consultancy lifecycle, from
market intelligence and business development to recruitment fulfilment,
finance, governance and independent appliance recovery. It is a proposed
design, not a statement of production readiness.

### Business operations

[![Hello Works Consultants — proposed enterprise architecture](docs/hello-works-architecture.svg)](docs/hello-works-architecture.svg)

*Select the diagram to view the full-size, scalable architecture.*

Service lines: permanent placement, executive search, contract staffing,
recruitment process outsourcing, campus and international recruitment.
Temporary staffing and payroll outsourcing require additional design and
jurisdiction-specific review.

### Compliance, data and operational controls

| Shared control plane | Proposed services and safeguards |
|---|---|
| Authoritative records | EspoCRM for clients; dedicated ATS for applicants; ERPNext for finance; Frappe HR for staff; n8n for workflow execution metadata only |
| Data and documents | PostgreSQL, MariaDB, pgvector, Nextcloud and Apache Tika; protected document storage, versions, malware checks and provenance |
| Local AI | Ollama; manually selected, individually licensed models; explainable matching; prompt-injection and disclosure controls |
| Privacy lifecycle | Access, correction, deletion, retention, lawful basis, residency and cross-border transfers, including derived data and embeddings |
| Communications | Approved email, calendar and messaging; multilingual support; SPF, DKIM, DMARC; opt-out, suppression and bounce handling |
| Identity and security | Keycloak, MFA, Caddy, OpenBao, least privilege, TLS, segmented networks, controlled egress and protected administration |
| Reliability | Idempotency, bounded retries, failure queues, recovery, audit trails, emergency suspension and incident response |
| Monitoring and supply chain | Prometheus, Grafana, dependency inventory, SBOM, licence assessment, vulnerability scanning, pinned releases and rollback |

No external platform or country is automatically approved. Unknown,
expired or conflicting policies and policy service failures must block
protected operations. Human approval requires policy re-evaluation before
execution. No unauthorised scraping, no autonomous candidate rejection,
and no external AI processing without separate approval.

### Appliance infrastructure and disaster recovery

RAID provides disk redundancy, not an independent backup. The operating
system must be disposable while business data and configuration remain
recoverable. Restic or BorgBackup are provisional backup candidates.

### Engineering and release pipeline

Pragna is an R&D environment only, not a production dependency. Use
`loom_` for shared components, preserve existing `daia_` compatibility,
and use `hwc_` for Hello Works-specific functionality. All components,
including free-edition capabilities, require release, licensing, security
and redistribution verification. Live operations remain disabled until
the relevant approval and acceptance gates pass.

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
