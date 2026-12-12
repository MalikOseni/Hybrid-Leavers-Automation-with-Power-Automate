# Lab 1 diagrams

GitHub renders the Mermaid diagrams below directly. Source diagrams and PNG previews are kept alongside this document.

## Architecture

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

## Sequence

```mermaid
sequenceDiagram
    autonumber
    actor HR as HR Officer
    participant SP as SharePoint
    participant PA as Power Automate
    actor MGR as Line Manager
    participant KV as Key Vault
    participant G as Microsoft Graph
    participant AA as Azure Automation
    participant AD as DC01 Hybrid Worker
    participant CS as Entra Cloud Sync
    participant EXO as Exchange Online
    participant LOG as Audit Log and Teams

    HR->>SP: Submit leaver request
    SP-->>PA: New request trigger
    PA->>MGR: Request approval
    MGR-->>PA: Approve or reject
    alt Rejected
        PA->>SP: Set status Rejected
        PA->>HR: Notify rejection
    else Approved
        PA->>KV: Retrieve Graph secret
        KV-->>PA: Secret (secure output)
        PA->>G: Read user and snapshot access
        G-->>PA: User, groups, MFA, devices and licences
        PA->>LOG: Record access snapshot
        PA->>G: Revoke sign-in sessions
        PA->>AA: Start AD runbook
        AA->>AD: Reset password, disable, remove groups, move OU
        AD-->>AA: Runbook result
        AA-->>PA: Result
        loop Poll for sync
            CS->>G: Sync disabled account state
            PA->>G: Check accountEnabled
        end
        PA->>G: Remove cloud-only groups and MFA methods
        PA->>AA: Start mailbox runbook
        AA->>EXO: Convert to shared and grant manager access
        EXO-->>AA: Result
        AA-->>PA: Result
        opt RetireDevices selected
            PA->>G: Retire managed devices
        end
        PA->>G: Remove licences
        PA->>LOG: Log completion and notify stakeholders
    end
```

## Use case

```mermaid
flowchart LR
  HR([HR Officer]) --> A[Submit leaver request]
  M([Line Manager]) --> B[Approve or reject]
  A --> C[Orchestrate offboarding]
  B --> C
  C --> D[Snapshot access]
  C --> E[Revoke sessions]
  C --> F[Disable AD identity]
  C --> G[Remove AD and cloud groups]
  C --> H[Remove authentication methods]
  C --> I[Convert mailbox]
  C --> J[Retire devices when requested]
  C --> K[Remove licences]
  C --> L[Write audit log]
  IT([IT Operations]) --> N[Review failures and alerts]
  C --> N
```
