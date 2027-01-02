# Webhooks, secrets, security features, and integrations

## Webhooks

Support creating, inspecting, editing, testing, diagnosing, and deleting webhooks. Inspect endpoint ownership, event scope, active state, recent deliveries, response codes, retries, and failure patterns. Verify signature-validation expectations and secret handling. Never print webhook secrets. Deleting or materially changing a production integration requires explicit authorization.

## Secrets and variables

Inspect names, metadata, scopes, references, and usage without revealing values. Never read back, log, echo, or include secret values in reports. Creating, updating, or deleting secrets and sensitive variables requires explicit authorization. Check environment/repository/organization scope and dependent workflows before changes.

## GitHub security features

Support contextual use of Dependabot, security alerts, advisories, Code Scanning, Secret Scanning, Dependency Review, vulnerability reports, and security policies. The skill may triage and administer GitHub security features, but does not implement application vulnerability fixes. Do not expose secret values or sensitive vulnerability details to unauthorized audiences.

## Audit log and activity

Query and interpret audit events and repository activity when relevant to a task or investigation. Distinguish confirmed audit evidence from inference. Respect available retention, permissions, and privacy boundaries.

## Codespaces

Inspect and manage Codespaces contextually when requested: list, create, start, stop, rebuild, and diagnose supported operations. Destructive removal, billing-impacting actions, and organization policy changes require explicit authorization.

## External integrations

Support GitHub Apps, OAuth integrations, deployment integrations, and external services as appropriate. Verify scopes, ownership, callback URLs, permissions, and data flow. Never request or store credentials. Stop when required authorization is missing; do not use alternate credentials.

## GitHub Copilot

GitHub Copilot management is outside this skill's scope.
