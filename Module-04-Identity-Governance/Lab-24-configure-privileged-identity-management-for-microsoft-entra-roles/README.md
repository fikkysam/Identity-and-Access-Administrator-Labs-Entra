# Lab 24 – Configure Privileged Identity Management for Microsoft Entra Roles

## Objective
Configure and validate Privileged Identity Management (PIM) for a Microsoft Entra directory role, including role settings, eligible assignment, time-limited activation, approval, and assignment removal.

## Environment and test identity
- Tenant: `fikayo.onmicrosoft.com`
- Directory role: **Compliance Administrator**
- Test identity: **jones** (`jones@fikayo.onmicrosoft.com`)
- Scope: **Directory** (tenant-wide directory role)

The lab guide's sample identity was replaced with **jones** intentionally. This was a deliberate tenant-specific test choice, not an accidental substitution.

## Implementation

### 1. Review role settings
Opened **Privileged Identity Management → Microsoft Entra roles → Settings → Compliance Administrator**.

Reviewed the Assignment settings:
- **Allow permanent eligible assignment** was enabled.
- **Allow permanent active assignment** was enabled.
- **Require Azure Multi-Factor Authentication on active assignment** was not enabled.
- **Require justification on active assignment** was enabled.

Reviewed the Notification settings and retained the displayed default recipient selections. No additional notification recipients were added.

### 2. Create an eligible role assignment
Created an eligible **Compliance Administrator** assignment for **jones** at **Directory** scope. The assignment was shown under Eligible assignments with permanent eligibility.

### 3. Submit a time-limited activation request
Signed in as **jones**, opened **My roles → Microsoft Entra roles**, and selected **Activate** for Compliance Administrator.

- Requested activation duration: **2 hours**
- Justification: the tenant's test justification text
- Result: Entra confirmed that the activation request was scheduled.

### 4. Approve the activation request
As the administrator, opened **PIM → Approve requests** and reviewed the activation request:
- Role: Compliance Administrator
- Requestor: jones
- Resource: fikayo
- Request type: Member add
- Requested period: 2 hours

Submitted the approval. The request disappeared from the pending activation requests list after processing.

### 5. Verify activation
Returned to **jones → My roles → Microsoft Entra roles → Active assignments**. The Compliance Administrator role showed state **Activated**, with a time-limited end time. This verified that the eligible assignment could be activated and that the approval workflow completed.

### 6. Remove the eligible assignment
Returned to the administrator role assignment view, selected the eligible Compliance Administrator assignment for **jones**, and removed it. Refreshed the role assignment view and verified **No results** under both Eligible assignments and Active assignments for this role/member view.

## Validation results

| Validation | Result |
|---|---|
| Compliance Administrator role settings reviewed | Verified |
| Eligible assignment created for jones | Verified |
| Two-hour activation request submitted | Verified |
| Administrator approval submitted | Verified |
| Role appeared as Activated | Verified |
| Eligible assignment removed | Verified |
| No eligible or active assignment remained | Verified |

## Scope and limitations
The role assignment was created at Directory scope. The restricted-scope option was not changed or tested in this tenant, so no restricted-scope behavior is claimed.

## Security notes
- Use eligible access rather than standing active access where operationally appropriate.
- Keep activation duration limited to the task requirement.
- Require a meaningful activation justification and use approval workflows for privileged roles.
- Remove temporary test assignments after validation.
- Do not publish credentials, tokens, or sensitive tenant data in evidence.

## Evidence
The curated evidence package contains **8 selected screenshots** covering the essential lifecycle without duplicate or repetitive views:

1. Compliance Administrator role assignment settings.
2. jones's eligible Compliance Administrator assignment.
3. Two-hour activation duration and justification.
4. Confirmation that the activation request was scheduled.
5. Administrator approval request details.
6. jones's activated Compliance Administrator assignment.
7. Confirmation prompt to remove the eligible assignment.
8. Final verification that the assignment was removed and no active assignment remained.

The eight selected images are listed in the adjacent `screenshots/README.md`. The ZIP archive is prepared locally; the PNG binaries have not yet been uploaded to this repository.

**Status: Completed.**
