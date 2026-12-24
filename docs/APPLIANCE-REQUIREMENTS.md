# Hello Works Appliance Requirements

Status: Architectural baseline
Implementation and individual product selections pending.

## Platform architecture

- Independent Hello Works application repository.
- Independent Hello Works installation ISO.
- Shared Loom appliance engineering platform.
- No Pragna production dependency.
- Version-controlled reusable components.
- No unnecessary source duplication.

## Namespaces

- loom_: Shared appliance functionality.
- daia_: Existing implementation and compatibility.
- pragna_: Pragna-specific functionality.
- hwc_: Hello Works-specific functionality.
- sharan_: Future recovery appliance functionality.

Existing DAIA modules shall not be renamed without
dependency inspection and regression testing.

## Business services

- Market intelligence and opportunity discovery.
- Indian and international client acquisition.
- CRM and client relationship management.
- Dedicated applicant tracking system.
- Candidate sourcing and voluntary registration.
- Recruitment fulfilment and interview management.
- Permanent placement and executive search.
- Contract staffing and recruitment outsourcing.
- Campus and international recruitment.
- Client, candidate and management portals.
- Contracts, invoicing and payment tracking.
- Recruiter performance and placement analytics.

Temporary staffing and payroll outsourcing require
additional design and jurisdiction-specific review.

## Communications

- Corporate email and shared mailboxes.
- Calendar and interview scheduling.
- Approved messaging integrations.
- Communication templates and history.
- Suppression, opt-out and bounce handling.
- SPF, DKIM and DMARC provisions.
- Multilingual communications.
- Human approval and compliance enforcement.

## Data and document management

- Authoritative ownership of business records.
- Candidate identity and duplicate detection.
- Resume version history.
- Malware scanning of uploads.
- Document classification and access control.
- Consent and source provenance.
- Controlled candidate disclosure.
- Retention and deletion across derived records.
- Protection of embeddings, logs and backups.
- Multi-language, currency and timezone support.

## AI governance

- Local AI preferred.
- Model-specific licensing review.
- Explainable candidate matching.
- Prompt injection and data disclosure controls.
- Human review of consequential decisions.
- No autonomous candidate rejection.
- No autonomous policy changes.
- Dedicated isolation for privileged sandbox workloads.

## Storage architecture

- OS: 2 x 500 GB RAID 1.
- Data: 2 x 1 TB RAID 1.
- GParted for partition administration.
- mdadm for software RAID administration.
- SMART monitoring and disk failure alerts.
- Separate NAS or SAN backup provision.
- Encrypted and versioned backups.
- Offline or off-site backup provision.
- PostgreSQL point-in-time recovery.
- Backup integrity and restoration testing.
- Independent OS replacement and data recovery.
- UPS monitoring and graceful shutdown.

The operating system is disposable.
Business data and configuration must be recoverable.

## Security and administration

- Default-deny external operations.
- Identity management and MFA.
- Role-based access and scoped credentials.
- Protected administrative interfaces.
- Network segmentation and controlled egress.
- Secrets management.
- Service monitoring and security alerts.
- Workflow failure recovery and bounded retries.
- Emergency suspension of external automation.
- Incident response procedures.
- Dependency inventory and vulnerability scanning.
- Verified software updates and rollback.
- Operational and compliance audit trails.

## Component assessment

Preferred candidate technologies:

- n8n, PostgreSQL, pgvector.
- Ollama and Apache Tika.
- EspoCRM, ERPNext and Frappe HR.
- Open Policy Agent, Keycloak and OpenBao.
- SearXNG, Nextcloud and Metabase.
- Caddy, Prometheus and Grafana.
- Restic or BorgBackup.
- QEMU/KVM.

ATS selection remains pending.

All products require exact release, licence,
security, free-edition feature and redistribution
assessment before appliance inclusion.

## Production acceptance gates

- Reproducible deployment.
- Security and isolation testing.
- Jurisdiction and platform approval.
- Synthetic end-to-end recruitment testing.
- Backup and restoration verification.
- Human approval workflow verification.
- Physical ISO installation and recovery testing.
- Explicit production activation approval.
