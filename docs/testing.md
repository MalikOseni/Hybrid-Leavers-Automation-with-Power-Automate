# Test plan

Use synthetic test users only. The tests below are targets; mark them as passed only after capturing real run evidence.

| Test | Setup | Expected result | Evidence |
|---|---|---|---|
| Happy path | Submit request for a normal synced test user and approve | Request completes, audit rows exist, access removed in planned order | Flow run, audit log, AD and Entra state |
| Rejected request | Manager rejects | Request is Rejected and no access changes occur | Approval outcome and unchanged account |
| AD runbook failure | Stop worker or provide a controlled invalid test parameter | Catch logs failure, request becomes Needs attention, IT is alerted | Failed runbook and flow Catch scope |
| Invalid UPN | Use a deliberately non-existent test identity | Lookup fails safely; no destructive step runs | Flow run history |
| Cloud-only identity | Submit an Entra-only test identity | Flow identifies unsupported identity and exits without changes | Flow run and audit entry |
| Device retirement disabled | Set RetireDevices to No | Device retire action is skipped | Flow run and audit log |

## Evidence checklist

- [ ] Request and manager approval.
- [ ] Snapshot captured before changes.
- [ ] Sign-in sessions revoked.
- [ ] AD account disabled and moved to Leavers OU.
- [ ] Synced disabled state visible in Entra.
- [ ] AD and cloud-only group handling verified.
- [ ] Authentication method handling verified.
- [ ] Shared mailbox and manager access verified.
- [ ] Intune retirement verified when enabled.
- [ ] Licence removal verified after mailbox conversion.
- [ ] Audit log captures successes, failures and skips.
- [ ] No secret, token or random password appears in run history.
