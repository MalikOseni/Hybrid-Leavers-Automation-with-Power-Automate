# Security and permissions

This document records the intended security posture. Actual permissions must be verified in the tenant and evidence added before claiming implementation.

## Graph application permissions planned

| Permission | Intended use |
|---|---|
| User.ReadWrite.All | Read user and manager data and perform supported user operations |
| User.RevokeSessions.All | Revoke sign-in sessions |
| GroupMember.ReadWrite.All | Read and remove cloud group membership |
| UserAuthenticationMethod.ReadWrite.All | Read and delete supported authentication methods |
| LicenseAssignment.ReadWrite.All | Remove assigned licences |
| DeviceManagementManagedDevices.Read.All | Find the user's managed devices |
| DeviceManagementManagedDevices.PrivilegedOperations.All | Retire managed devices |

Grant admin consent only after reviewing whether each permission is required. Application permissions are powerful; use a dedicated lab tenant and synthetic identities.

## Secret handling

- Store the Graph client secret in Key Vault.
- Enable secure inputs and outputs for secret and token handling in Power Automate.
- Never print or log client secrets, access tokens, passwords or authentication material.
- Use placeholders in documentation and deployment templates.
- Production should prefer certificate-based or managed identity authentication where supported.

## Active Directory

The AD runbook should run as a delegated service account with only the rights required to manage the lab OUs and group memberships. Do not run routine offboarding as Domain Admin.

## Exchange Online

The mailbox runbook uses the Automation account's system-assigned managed identity. Validate Exchange application access and role assignments in the tenant before running it.

## Operational safeguards

- Require manager approval before destructive actions.
- Snapshot access before removal.
- Do not delete the user account in this workflow.
- Convert the mailbox before removing its licence.
- Use a dedicated test forest, test users and test mailboxes.
- Review retention, litigation hold and mailbox size before licence removal.
- Retire devices rather than issuing a full wipe automatically.
- Record failures and route them to IT.
