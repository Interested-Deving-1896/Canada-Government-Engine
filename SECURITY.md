# Security Policy

Report vulnerabilities in CGE code, workflows, ingestion tooling, and integrations. Do not put secrets, personal information, restricted government information, classified material, or exploit details in public issues.

Until a private reporting channel is verified, use GitHub's private security advisory feature if enabled. Otherwise contact maintainers through a trusted private channel without including credentials in public tickets.

## Ingestion controls
- Never place credentials in clone URLs, command arguments, logs, artifacts, or manifests.
- Use least-privilege, short-lived credentials through approved secret stores.
- Treat repositories, archives, datasets, and workflow outputs as untrusted.
- Pin revisions; verify checksums and provenance.
- Require genuine no-write dry-run and explicit destination preflight.
- Fail closed on conflicts; never use an "ours" fallback that omits incoming content.
- Independently verify trees, ancestry, licenses, notices, and checksums.
- Exclude personal, confidential, restricted, classified, or operationally sensitive data.
- Redact sensitive details from audit records.

Security fixes target the current default branch. No separate supported-version commitment is made yet.
