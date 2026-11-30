# Module 04 – Plan and Implement an Identity Governance Strategy

**Labs:** 20–26

This module covers entitlement management catalogs, Terms of Use, external user lifecycle, access reviews, PIM for Microsoft Entra roles, Microsoft Sentinel Kusto queries, and Identity Secure Score.

See the individual lab folders for Microsoft instructions and implementation records.

## Lab 20 – Create and Manage a Catalog of Resources

[Implementation record](./Lab-20-create-and-manage-a-catalog/README.md) documents the Marketing catalog, resource onboarding, catalog owner verification, and recurring guest-user access review. The screenshots evidence index is in the lab's `screenshots/` folder.

## Lab 21 – Add Terms of Use and Acceptance Reporting

[Implementation record](./Lab-21-add-terms-of-use-and-acceptance-reporting/README.md) documents Terms of Use creation, Conditional Access integration, acceptance by Jones and Lami, consent reporting, audit events, My Account review, and updated-document reacceptance testing with Jones. The 17-image redacted evidence index and sanitized consent export are included. Screenshot PNG binaries are prepared locally and remain pending repository publication.

## Lab 22 – Manage the Lifecycle of External Users

[Implementation record](./Lab-22-manage-the-lifecycle-of-external-users/README.md) documents the external-user lifecycle controls: remove external users, block sign-in after the final access-package assignment ends, and set the removal delay to zero days. The saved configuration was verified as **Enabled**. The two evidence PNG screenshots are published at the lab folder root, and the screenshot evidence index is included. **Status: Completed.**

## Lab 23 – Creating Access Reviews for Internal and External Users

[Implementation record](./Lab-23-creating-access-reviews-for-internal-and-external-users/README.md) documents creation of two internal group access reviews using the Resource review template, Lami as reviewer, a 3-day duration, and annual recurrence. The requested sample group and reviewer were unavailable, so tenant-available alternatives were used. Both created review entries were verified as **Not started**. All four evidence PNG screenshots are published at the lab folder root, and the screenshot index is published. **Status: Completed.** See the lab's [screenshot evidence index](./Lab-23-creating-access-reviews-for-internal-and-external-users/screenshots/README.md).

## Lab 24 – Configure Privileged Identity Management for Microsoft Entra Roles

[Implementation record](./Lab-24-configure-privileged-identity-management-for-microsoft-entra-roles/README.md) documents the Compliance Administrator role settings, the intentional use of **jones** as the test identity, permanent eligible assignment, two-hour activation request, administrator approval, Activated state verification, and final assignment removal. The screenshot evidence index is published in the lab's [screenshots folder](./Lab-24-configure-privileged-identity-management-for-microsoft-entra-roles/screenshots/README.md). **Status: Completed.**
\n## Lab 25 – Microsoft Sentinel Kusto Queries for Microsoft Entra Data Sources\n\n**Status: Planned / skipped for now.** The optional Sentinel lab was deferred; no workspace, connector, or Kusto query configuration is claimed.\n\n## Lab 26 – Monitor and Manage Security Posture with Identity Secure Score\n\n[Implementation record](./Lab-26-monitor-and-manage-security-posture-with-identity-secure-score/README.md) documents the Identity Secure Score dashboard review (56.64% observed) and creation of the `user-high risk` Conditional Access policy. The policy includes all users except the MOD Administrator account, targets all resources, evaluates High and Medium user risk, requires risk remediation and Phishing-resistant MFA, and remains in **Report-only** mode. The screenshot evidence index is published; PNG binaries remain pending repository upload. **Status: Completed.**\n