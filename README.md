# Hybrid Leavers Automation with Power Automate

> A hybrid identity offboarding lab orchestrating Microsoft Entra ID, on-premises Active Directory, Exchange Online and Intune through Power Automate.

## Project status

This repository is the home of the implementation, scripts, architecture documentation, test evidence and deployment notes for the Hybrid Leavers Automation lab.

**Current implementation status:** Planning and Azure resource-group bootstrap. Do not treat any workflow or control as implemented until its evidence is committed here.

## Problem

Manual employee offboarding across on-premises Active Directory and Microsoft Entra ID can leave accounts, sessions, group memberships, devices and mailboxes in inconsistent states. This lab aims to coordinate those actions from a single HR request, require manager approval, preserve an access snapshot and record an auditable outcome.

## Target workflow

1. HR submits a leaver request in SharePoint.
2. The line manager approves or rejects it.
3. The flow looks up the identity and records a pre-removal snapshot.
4. Sign-in sessions are revoked.
5. An Azure Automation Hybrid Runbook Worker performs on-premises AD actions.
6. Entra Cloud Sync propagates the disabled state.
7. Cloud-only group memberships and authentication methods are removed.
8. An Exchange Online runbook converts the mailbox to shared and grants the manager access.
9. Intune devices are retired when requested.
10. Licences are removed after mailbox conversion.
11. The request, audit log and notifications are completed—or escalated for IT attention.

Account deletion is intentionally out of scope.

## Architecture

See [docs/architecture.md](docs/architecture.md) for the component diagram, trust boundaries and action order.

## Repository layout

```text
.
├── README.md
├── docs/
│   ├── architecture.md
│   ├── security-and-permissions.md
│   ├── testing.md
│   └── screenshots/
├── src/
│   ├── runbooks/
│   └── lab/
├── releases/
└── infra/                 # Optional Terraform extension
```

## Security principles

- Approval before destructive actions.
- Snapshot access before removing it.
- Keep secrets out of source control and flow run history.
- Use a delegated AD service account, not Domain Admin, for routine runbook actions.
- Keep synced identity attributes mastered in on-premises AD.
- Convert the mailbox before removing its licence.
- Log successes, failures and skipped actions.
- Use synthetic test identities and a dedicated lab environment.

## Important limitations

This is a learning lab, not a production-ready offboarding product. Production use requires a formal security review, least-privilege validation, retention/legal-hold decisions, managed authentication, operational monitoring, rollback procedures and testing against the organisation's policies.

## Deployment and configuration

Do not commit tenant IDs, subscription IDs, client secrets, access tokens, personal email addresses, production user data or exported solutions containing environment-specific values. Use placeholders and environment variables. Store secrets in an approved secret store.

Deployment instructions will be added after the solution and runbooks are tested.

## Testing

The target test cases are documented in [docs/testing.md](docs/testing.md). Screenshots and run evidence must be added only after the corresponding test has actually passed.

## Progress

- [x] Azure resource group created: `rg-leavers-lab` (UK South).
- [ ] Virtual network and domain controller.
- [ ] AD forest, OUs, groups and synthetic users.
- [ ] Entra Cloud Sync for the lab forest.
- [ ] Graph app registration and secret storage.
- [ ] Azure Automation account and Hybrid Runbook Worker.
- [ ] AD and Exchange runbooks.
- [ ] SharePoint request and audit lists.
- [ ] Solution-aware Power Automate flow.
- [ ] End-to-end tests and evidence.
- [ ] Sanitised solution export and demo.

## License

To be decided.
