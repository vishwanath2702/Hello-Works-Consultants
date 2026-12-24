# System Architecture

Status: Proposed architecture
Date: 24 December 2026

## 1. Architecture principles

- Modular and independently testable services.
- Compliance enforcement before protected actions.
- Self-hosted deployment where practical.
- Explicit ownership of business records.
- Least privilege and network isolation.
- Reproducible infrastructure.
- Recoverable business data.
- Version-controlled Loom platform reuse.
- No Pragna runtime dependency.

## 2. Architecture layers

### Access layer

Management, recruiters, clients and candidates.
Authentication, authorisation and secure portals.

### Orchestration layer

n8n coordinates workflows, schedules, events,
approval requests and service interactions.

n8n is not the authoritative business database.

### Business service layer

- Market intelligence.
- Client acquisition.
- Candidate discovery.
- Recruitment fulfilment.
- Business management.
- Reporting and analytics.

### Compliance layer

OPA policy decisions and dedicated enforcement
gateways protect data and external operations.

### Data and AI layer

PostgreSQL, vector search, document processing
and approved local AI services.

### External integration layer

Approved recruitment platforms, communication
services and authorised information sources.

## 3. Proposed record ownership

- EspoCRM: company and client relationship records.
- Recruitment service: candidate and application records.
- ERPNext: commercial and financial records.
- Frappe HR: internal workforce records.
- Document service: protected document objects.
- Compliance service: policy and decision records.
- n8n: workflow definitions and execution metadata.

Candidate records require a dedicated access boundary.
Direct unrestricted workflow database access is prohibited.

## 4. Network boundaries

- Public ingress network.
- Internal application network.
- Protected data network.
- Controlled external egress network.
- Administrative access boundary.

Workflow workers must not have unrestricted
external network access.

Credentials must be scoped to approved operations.

## 5. Workflow execution contract

1. Receive and validate an event.
2. Resolve actor, purpose and requested operation.
3. Resolve applicable jurisdiction and platform.
4. Request a compliance decision.
5. Obtain human review where required.
6. Re-evaluate the authorised action.
7. Execute through the enforcement gateway.
8. Record outcome and compliance decision.
9. Update the authoritative business record.

Denied or failed actions must not be retried
without appropriate re-evaluation.

## 6. Initial workflow catalogue

HW-WF-001: Global company discovery.
HW-WF-002: Hiring intelligence.
HW-WF-003: Client research and qualification.
HW-WF-004: Candidate discovery and registration.
HW-WF-005: Talent-to-company matching.
HW-WF-006: Client outreach approval.
HW-WF-007: Recruitment requirement intake.
HW-WF-008: Candidate shortlist review.
HW-WF-009: Interview coordination.
HW-WF-010: Placement and retention tracking.
HW-WF-011: Invoice preparation.
HW-WF-012: Compliance policy review.
HW-WF-013: Data rights request processing.
HW-WF-014: Management reporting.

All workflows start disabled for live operations.

## 7. Reliability requirements

- Idempotent business operations.
- Bounded retries and backoff.
- Duplicate detection.
- Failure queues and manual recovery.
- Execution correlation identifiers.
- Restricted execution data retention.
- Backup and restoration testing.
- Operational monitoring.

## 8. AI restrictions

AI-generated content is untrusted input.
AI cannot grant permissions or modify policy.
AI must not autonomously reject candidates.
External AI processing requires separate approval.

## 9. Deployment phases

Phase 1: Minimal orchestration infrastructure.
Phase 2: Policy decisions and enforcement.
Phase 3: Synthetic business workflow testing.
Phase 4: Approved business service integration.
Phase 5: Security and compliance validation.
Phase 6: Restricted pilot deployment.

No production activation before explicit approval.
