# Software Stack and Licensing Assessment

Status: Proposed candidates; verification pending

## Candidate components

| Component | Software | Indicative licence |
|---|---|---|
| Orchestration | n8n | Sustainable Use / enterprise terms |
| Database | PostgreSQL | PostgreSQL |
| Vector search | pgvector | PostgreSQL |
| AI runtime | Ollama | MIT |
| Document parsing | Apache Tika | Apache-2.0 |
| CRM | EspoCRM | AGPL-3.0 |
| ERP | ERPNext | GPL-3.0 |
| HR | Frappe HR | GPL-3.0 |
| Policy engine | Open Policy Agent | Apache-2.0 |
| Identity | Keycloak | Apache-2.0 |
| Secrets | OpenBao | MPL-2.0 |
| Search | SearXNG | AGPL-3.0 |
| Analytics | Metabase | AGPL / commercial editions |
| Documents | Nextcloud | AGPL / component-specific |
| Reverse proxy | Caddy | Apache-2.0 |
| Containers | Docker Engine and Compose | Component-specific |

Licence labels are indicative, not verified release
licence findings or legal conclusions.

## Mandatory acceptance gates

For every selected dependency:

1. Identify the exact upstream project and release.
2. Retrieve the applicable upstream licence.
3. Review commercial and hosted usage restrictions.
4. Review redistribution and modification obligations.
5. Verify required features in the selected edition.
6. Identify paid or proprietary dependencies.
7. Review security advisories and maintenance status.
8. Pin approved versions and container digests.
9. Record approval evidence.
10. Maintain a software bill of materials.

## n8n

n8n is source-available, not OSI open source.

Internal business use, external customer access,
embedded workflows and commercial hosting must
be assessed against applicable licence terms.

No enterprise feature is assumed available.

## AI models

Model licences are separate from runtime licences.
Every model requires individual approval.

## Search

SearXNG does not confer permission to collect
information from search results or upstream sources.

## Deployment decision

No component is approved for installation by this
document alone.

Begin with the smallest verified infrastructure
required for orchestration and policy enforcement.

Additional services are introduced incrementally.
