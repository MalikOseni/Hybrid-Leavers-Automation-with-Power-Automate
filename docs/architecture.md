# Architecture

## System view

The automation coordinates HR, SharePoint, Power Automate, Microsoft Graph, Azure Automation, a hybrid Active Directory forest, Entra Cloud Sync, Exchange Online and IT notifications.

```mermaid
flowchart TB
  HR[HR officer] --> SP[SharePoint: Leaver Requests]
  SP --> PA[Power Automate: approval and orchestration]
  MGR[Line manager] <--> PA
  PA --> KV[Key Vault]
  PA --> G[Microsoft Graph]
  G --> E[Entra ID: groups, MFA, devices, licences]
  PA --> AA[Azure Automation]
  AA --> HW[Hybrid Worker on DC01]
  HW --> AD[On-premises Active Directory]
  AD --> CS[Entra Cloud Sync]
  CS --> E
  AA --> EXO[Exchange Online]
  PA --> LOG[SharePoint audit log]
  PA --> MSG[Outlook and Teams]
```

## Action order

1. Approve the HR request.
2. Read the user and snapshot groups, authentication methods, devices and licences.
3. Revoke sign-in sessions.
4. Reset the password, disable the AD account, remove AD groups and move the account to the Leavers OU.
5. Wait for Cloud Sync to reflect the disabled state in Entra.
6. Remove cloud-only groups and authentication methods.
7. Convert the mailbox to shared and grant the manager access.
8. Retire managed devices when requested.
9. Remove licences only after mailbox conversion.
10. Write the outcome and notify HR, the manager and IT.

## Why sequencing matters

For synced identities, AD is authoritative for synced account properties and groups. The mailbox must be converted before its Exchange licence is removed. Session revocation is performed early to reduce the period in which existing sessions remain usable.

## Failure handling

The planned flow uses Try, Catch and Finally scopes. Catch records the failed action, sets the request to Needs attention and alerts IT. Completion is recorded only after the Try scope succeeds.

## Trust boundaries

- SharePoint holds HR request metadata and audit records.
- Key Vault stores the Graph client secret; it must never be committed to this repository.
- Graph application permissions control Entra and Intune operations.
- The AD runbook runs under a delegated service account, not Domain Admin.
- The Exchange runbook uses the Automation account managed identity.
- The hybrid worker is inside the lab domain and should be restricted to the lab network.
