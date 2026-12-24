# Global Compliance Architecture

Status: Proposed architecture
Date: 24 December 2026

## 1. Objective

Prevent unauthorised collection, processing,
disclosure and communication involving business
and personal information.

Compliance is a mandatory enforcement layer,
not an optional n8n workflow.

## 2. Policy decisions

Every protected action receives one decision:

- ALLOW
- DENY
- REVIEW_REQUIRED

REVIEW_REQUIRED does not authorise execution.
A reviewed action must be evaluated again.

Unknown, expired, missing or conflicting policies
must prevent execution.

Policy service failure must prevent execution.

## 3. Enforcement architecture

- Open Policy Agent as policy decision point.
- Dedicated gateways as policy enforcement points.
- Network restrictions preventing direct bypass.
- Scoped credentials unavailable to general workflows.
- Human approval service.
- Versioned policy registry.
- Append-oriented compliance audit records.

OPA alone cannot prevent network or database access.
Enforcement must be implemented independently.

## 4. Jurisdiction registry

Each jurisdiction record must contain:

- Country and applicable regional jurisdiction.
- Regulatory authority and official references.
- Applicable business and recruitment activities.
- Personal data processing requirements.
- Electronic communication restrictions.
- Employment and discrimination requirements.
- Recruitment licensing requirements.
- Cross-border transfer requirements.
- Retention and deletion obligations.
- Qualified reviewer and approval evidence.
- Effective date and review deadline.
- Policy version and activation status.

Applicable jurisdictions must be evaluated together.
A country identifier alone is insufficient.

## 5. Platform registry

Each platform record must contain:

- Platform identifier.
- Official terms and policy references.
- Approved API or access mechanism.
- Permitted operations.
- Permitted data categories.
- Commercial usage conditions.
- Storage and redistribution restrictions.
- Rate limits and credential scopes.
- Policy review date.
- Approval evidence and activation status.

Public visibility does not imply permission
for automated collection or redistribution.

## 6. Protected actions

- Company information collection.
- Business contact collection.
- Candidate information collection.
- Resume processing.
- AI-assisted candidate matching.
- Email and messaging.
- Candidate profile disclosure.
- External AI processing.
- Cross-border data transfer.
- Personal data export.
- Retention and deletion operations.
- External platform writes.

## 7. Decision context

- Actor and assigned role.
- Workflow and operation identifier.
- Requested purpose.
- Source and destination.
- Applicable jurisdictions.
- Platform and access method.
- Data categories.
- Lawful processing basis.
- Consent evidence where required.
- Communication preferences.
- Policy versions.
- Human approval evidence.
- Request timestamp and correlation identifier.

Missing required context results in denial.

## 8. Candidate protection

- No unauthorised resume harvesting.
- No autonomous hiring or rejection.
- No protected-attribute discrimination.
- No unnecessary sensitive data collection.
- Explainable job-related matching.
- Human review and correction mechanisms.
- Authorised disclosure only.
- Data access, correction and deletion procedures.

## 9. Client outreach protection

- Verify lawful and permitted contact methods.
- Apply jurisdiction-specific marketing rules.
- Enforce suppression and opt-out lists.
- Require approval before live campaigns.
- Respect platform terms and rate limits.
- Prohibit deceptive identity or impersonation.
- Prohibit CAPTCHA and access-control bypass.

## 10. Audit

Record decisions, policy versions, timestamps,
correlation identifiers and responsible actors.

Avoid raw resumes, message bodies and unnecessary
personal information in compliance logs.

Audit retention must itself be policy-controlled.

## 11. Policy maintenance

Monitor approved official regulatory sources and
platform policy publications.

Changes trigger review, not automatic approval.

Expired or invalid policies suspend affected actions.

## 12. Initial activation state

No jurisdiction is approved.
No external platform is approved.
No live personal data processing is approved.
No external communications are approved.

Development uses synthetic fixtures only.

Qualified legal review is required before activation.
