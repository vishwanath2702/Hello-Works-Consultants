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

```mermaid
flowchart TD
    USERS["Employers · Candidates · Recruiters · Management"]
    ACCESS["Secure portals and communications<br/>Caddy · Keycloak · MFA · roles · email · calendar"]
    ORCH["n8n · Event-driven workflow orchestration"]
    POLICY["Mandatory compliance and human approval<br/>All protected actions pass through enforcement gateways"]
    USERS --> ACCESS --> ORCH
    POLICY -.-> ORCH

    subgraph CLIENTS["Client acquisition · India and international"]
      direction TB
      M["Market intelligence<br/>Hiring signals · expansion · tenders · empanelment"]
      C["Approved company research and qualification<br/>Source provenance · deduplication · permitted contact routes"]
      CRM["EspoCRM · Business development<br/>Approved outreach · meetings · proposals · partnerships"]
      DEMAND["Agreements and job requirement intake"]
      M --> C --> CRM --> DEMAND
    end

    subgraph TALENT["Candidate acquisition · India and international"]
      direction TB
      S["Talent discovery<br/>Registration · referrals · campuses · authorised platforms"]
      ONBOARD["Privacy notices and lawful processing<br/>Resume upload · malware check · Tika extraction"]
      POOL["Protected talent pool<br/>Skills · experience · availability · resume versions"]
      T2C["Talent-driven business opportunities"]
      S --> ONBOARD --> POOL --> T2C
    end

    ORCH --> M
    ORCH --> S
    DEMAND --> MATCH
    T2C --> MATCH
    MATCH["Two-way AI-assisted matching<br/>Ollama · pgvector · job-related explanations"]
    MATCH --> HUMAN["Recruiter review<br/>Suitability · bias checks · authorised candidate disclosure"]
    HUMAN --> ATS["Dedicated ATS · Selection pending<br/>Shortlist · submit · interview · feedback · offer"]
    ATS --> JOIN["Joining · placement · retention follow-up"]
    JOIN --> ERP["ERPNext · Commercial and financial records<br/>Agreements · multi-currency invoices · receivables"]
    JOIN --> HR["Frappe HR · Internal workforce management"]
    ERP --> REPORT["Management reporting · Metabase<br/>Conversion · costs · productivity · placement analytics"]
    HR --> REPORT
    REPORT -. "Repeat business and process improvement" .-> CRM
    JOIN -. "Refresh candidate availability" .-> POOL

    classDef demand fill:#e2efff,stroke:#5a83b6,color:#162f51
    classDef talent fill:#e4f5eb,stroke:#5d9b7b,color:#183b2c
    classDef governance fill:#fff0d9,stroke:#b68a45,color:#4d3718
    classDef core fill:#eee7fc,stroke:#9b83c5,color:#362451
    classDef business fill:#e8edf4,stroke:#8191a6,color:#253349
    class M,C,CRM,DEMAND demand
    class S,ONBOARD,POOL,T2C talent
    class POLICY,HUMAN governance
    class ORCH,MATCH,ATS,JOIN core
    class USERS,ACCESS,ERP,HR,REPORT business
```

Service lines: permanent placement, executive search, contract staffing,
recruitment process outsourcing, campus and international recruitment.
Temporary staffing and payroll outsourcing require additional design and
jurisdiction-specific review.

### Compliance, data and operational controls

```mermaid
flowchart TD
    SOURCES["Approved sources and external platforms<br/>APIs · permitted access · terms · rate limits"]
    JUR["Jurisdiction register<br/>Privacy · employment · licensing · retention · transfers"]
    PLATFORM["Platform and source policy register<br/>Approval evidence · version · expiry"]
    REQ["Protected operation requested by n8n or a service"]
    CONTEXT["Validate actor, purpose, data, source, destination,<br/>lawful basis, consent, permissions and applicable policy"]
    OPA{"Open Policy Agent<br/>Policy decision"}
    REVIEW["Human review and approval"]
    BLOCK["Block · audit · escalate"]
    GATE["Enforcement gateways<br/>Scoped credentials · controlled egress"]
    EXEC["Execute authorised action"]
    AUDIT["Record outcome and policy version<br/>Actor · timestamp · correlation ID"]
    RECORDS["Update authoritative record"]
    MONITOR["Monitor regulatory and platform changes<br/>Suspend affected operations until approved"]

    SOURCES --> PLATFORM
    JUR --> OPA
    PLATFORM --> OPA
    REQ --> CONTEXT --> OPA
    OPA -->|ALLOW| GATE --> EXEC --> AUDIT --> RECORDS
    OPA -->|REVIEW REQUIRED| REVIEW --> CONTEXT
    OPA -->|DENY or unavailable| BLOCK --> AUDIT
    MONITOR -.-> JUR
    MONITOR -.-> PLATFORM

    classDef gov fill:#fff0d9,stroke:#b68a45,color:#4d3718
    classDef allow fill:#e4f5eb,stroke:#5d9b7b,color:#183b2c
    classDef deny fill:#fce4e4,stroke:#bd7474,color:#512525
    classDef core fill:#e8edf4,stroke:#8191a6,color:#253349
    class SOURCES,JUR,PLATFORM,OPA,REVIEW,MONITOR gov
    class GATE,EXEC,RECORDS allow
    class BLOCK deny
    class REQ,CONTEXT,AUDIT core
```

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

```mermaid
flowchart TD
    HWC["Hello Works · Dedicated installation ISO"]
    LOOM["Loom reusable appliance platform · Debian Linux"]
    RUNTIME["Isolated business services<br/>Docker Engine and Compose"]
    OS["OS storage · RAID 1<br/>2 × 500 GB disks · replaceable OS"]
    DATA["Business data · RAID 1<br/>2 × 1 TB disks · persistent records and configuration"]
    BACKUP["Independent NAS or SAN<br/>Encrypted, versioned backups"]
    COPY["Additional offline or off-site backup"]
    RECOVER["Verified restore and disaster recovery<br/>Database point-in-time recovery · configuration restore"]
    ADMIN["GParted · mdadm · SMART · UPS<br/>Hardware monitoring and graceful shutdown"]

    HWC --> LOOM --> RUNTIME
    RUNTIME --> OS
    RUNTIME --> DATA
    DATA --> BACKUP --> COPY
    BACKUP --> RECOVER
    COPY --> RECOVER
    RECOVER -. "Restore after OS replacement" .-> DATA
    ADMIN -.-> OS
    ADMIN -.-> DATA

    classDef platform fill:#eee7fc,stroke:#9b83c5,color:#362451
    classDef storage fill:#e2efff,stroke:#5a83b6,color:#162f51
    classDef recovery fill:#e4f5eb,stroke:#5d9b7b,color:#183b2c
    class HWC,LOOM,RUNTIME platform
    class OS,DATA,ADMIN storage
    class BACKUP,COPY,RECOVER recovery
```

RAID provides disk redundancy, not an independent backup. The operating
system must be disposable while business data and configuration remain
recoverable. Restic or BorgBackup are provisional backup candidates.

### Engineering and release pipeline

```mermaid
flowchart TD
    LAB["Pragna laptop<br/>Synthetic R&D and integration tests"]
    LOOM["Loom development desktop<br/>Guarded implementation and regression tests"]
    GIT["Hello Works GitHub repository<br/>Versioned source · no production data or secrets"]
    ISO["Dedicated Hello Works ISO<br/>Physical install and recovery verification"]
    GATE{"Acceptance gates<br/>Licences · compliance · security · recovery"}
    PILOT["Explicit approval · restricted production pilot"]
    LAB --> LOOM --> GIT --> ISO --> GATE
    GATE -->|Pass and approved| PILOT
    GATE -->|Rework required| LAB

    classDef stage fill:#e8edf4,stroke:#8191a6,color:#253349
    classDef review fill:#fff0d9,stroke:#b68a45,color:#4d3718
    classDef release fill:#e4f5eb,stroke:#5d9b7b,color:#183b2c
    class LAB,LOOM,GIT,ISO stage
    class GATE review
    class PILOT release
```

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
