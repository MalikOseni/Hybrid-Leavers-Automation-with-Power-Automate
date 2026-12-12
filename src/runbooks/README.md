# Runbooks

Place the tested PowerShell runbooks in this directory:

- `Invoke-LeaverAD.ps1` — PowerShell 5.1, executed on the Hybrid Runbook Worker inside the lab domain.
- `Invoke-LeaverMailbox.ps1` — PowerShell 7.2 or later, executed in Azure Automation with the managed identity.

Do not add scripts that have not been validated in the lab. The design and expected parameters are in the lab guide. Keep secrets and real user data out of runbook output.
