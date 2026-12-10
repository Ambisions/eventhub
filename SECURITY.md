# Security Policy

## Current status

EventHub does not yet have a formal public release tag. The `main` branch is the active development branch, and security fixes are currently evaluated only for the code on `main`.

This policy does not promise a stable API, an LTS branch, a patch schedule, production-grade security support, or a response-time SLA.

## Reporting a vulnerability

EventHub uses GitHub Private Vulnerability Reporting for security disclosures.

To report a security vulnerability privately:

1. Open the repository's **Security** tab on GitHub and select **Report a vulnerability** (`https://github.com/Ambisions/eventhub/security/advisories/new`).
2. Provide a clear description of the issue, affected module(s) or endpoint(s), reproduction steps using synthetic data, and potential security impact.

Do not disclose sensitive vulnerability details, credentials, secrets, exploit instructions, or private logs in a public issue, pull request, or discussion.

## Scope and expectations

Reports will be evaluated against the current `main` branch. There is no released `v1.0`, supported-version matrix, guaranteed remediation timeline, or security response SLA.

Please do not include real tokens, passwords, personal data, or production infrastructure details in any public reproduction. Use synthetic data when documenting a non-sensitive security hardening change.
