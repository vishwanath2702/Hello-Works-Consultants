# Development Governance

## Repository

Public GitHub repository.
Repository content must be suitable for public disclosure.
Default branch: main.

## Development workflow

1. Inspect the local and GitHub baseline.
2. Verify branch, remote HEAD and worktree.
3. Prepare a numbered guarded implementation.
4. Execute implementation and regression checks.
5. Produce a timestamped step report.
6. Obtain explicit approval before commit and push.
7. Verify local and remote HEAD alignment.

## Approval gates

Explicit approval is required for:

- Commits and pushes.
- Production deployments.
- External service activation.
- Paid subscriptions and API services.
- Live personal data processing.
- Automated external communications.

## Security

Never commit credentials, tokens, resumes,
candidate records, client records or production data.

Use synthetic fixtures for development and testing.

## AI governance

AI must not bypass compliance policies.
AI must not autonomously reject candidates,
approve contracts or interpret laws as permissions.

## Compliance governance

Policies must be version-controlled, reviewed
and tested before activation.

Unknown permissions must result in denial
or authorised human review.
