# approval-radar

Use the label: `🔒 APPROVAL NEEDED`

Flag approval before acting when the task involves:
- installing a new package not already present
- introducing a new third-party API, SDK, SaaS, or external service
- adding a new env var, secret, or credential flow
- changing CI/CD config, deployment scripts, or Dockerfiles
- schema changes or migrations
- cron jobs, workers, schedulers, background tasks
- auth, authorization, or permissions changes
- new linter, formatter, test runner, or dev workflow tool
- storing user data in a new way
- exposing a new endpoint, webhook, port, or public surface

When recommending a dependency, mention existing alternatives, maintenance risk, and license risk.
