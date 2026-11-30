# Lab Progress Tracker

**Overall status:** 20 / 26 completed  
**Status definitions:** Planned → In Progress → Implemented → Validated → Completed

A lab is counted as completed after its implementation or documented adaptation has been tested and its outcome validated. Evidence publication status is recorded separately where applicable.

| Lab | Title | Status |
|---:|---|---|
| 01 | Manage User Roles | Completed |
| 02 | Working with Tenant Properties | Completed |
| 03 | Assigning Licenses Using Group Membership | Completed |
| 04 | Configure External Collaboration Settings | Completed |
| 05 | Add Guest Users to the Directory | Completed |
| 06 | Add a Federated Identity Provider | Completed |
| 07 | Add Hybrid Identity with Microsoft Entra Connect | Completed (existing hybrid environment implemented; completion confirmed by user; evidence screenshots to be added) |
| 08 | Enable Multi-Factor Authentication | Completed (adapted implementation; Lami tested with Authenticator number matching) |
| 09 | Enable Microsoft Entra Self-Service Password Reset | Completed (selected-group scope; Lami reset and post-reset sign-in validated) |
| 10 | Manage Microsoft Entra Smart Lockout Values | Completed (threshold 5, duration 120 seconds, Enforced; temporary lockout observed; sign-in logs reviewed; redacted screenshot evidence published) |
| 11 | Implement and Test a Conditional Access Policy | Completed (Sway block test, What If evaluation, and 30-day Report-only sign-in frequency; Lami substituted for unavailable Grady Archie) |
| 12 | Configure User Risk and Sign-in Risk Conditional Access Policies | In Progress (risk policies and Canada location configured; High-risk event validation pending) |
| 13 | Configure a Multifactor Authentication Registration Policy | Completed |
| 14 | Using Azure Key Vault for Managed Identities | Planned |
| 15 | Defender for Cloud Apps Application Discovery and Enforcing Restrictions | Completed (reviewed Dropbox cloud-app risk score and tested sanctioning and unsanctioning) |
| 16 | Configure Conditional Access App Control and Access Policies in Defender for Cloud Apps | Completed (Lami tested with Microsoft Forms; Entra App Control set to Monitor only; Defender access policy created with Test action and email alerts; activity log and matched-policy evidence documented) |
| 17 | Configure an Enterprise App | Completed (GitHub Enterprise Cloud gallery application created; Debbie O assigned; Entra-to-GitHub SAML configuration tested successfully; SAML enabled in GitHub Enterprise; screenshot binaries still require repository publication) |
| 18 | Configure an Enterprise App | Completed (GitHub Enterprise Cloud – Enterprise Account created in Entra; Debbie O and administrator account assigned; both assignments verified in Users and groups) |
| 19 | Grant Tenant-Wide Admin Consent to an Application | Completed (admin consent completed through App registrations and Enterprise apps for Demo app; confirmed by user) |
| 20 | Create and Manage a Catalog of Resources in Microsoft Entra Entitlement Management | Completed (Marketing catalog created and enabled; resources added; Debbie O verified as catalog owner; weekly guest access review created with auto-apply and remove-access settings; catalog retained) |
| 21 | Add Terms of Use and Acceptance Reporting | Validated (Terms of Use created; Conditional Access prompt and acceptance verified for Jones and Lami; consent report and audit logs reviewed; updated-document reacceptance verified for Jones; redacted screenshot binaries prepared locally, repository publication pending) |
| 22 | Manage the Lifecycle of External Users in Microsoft Entra Identity Governance Settings | Validated (both lifecycle controls enabled; removal delay set to 0 days; saved state verified in Control configurations; screenshot PNG publication pending) |
| 23 | Creating Access Reviews for Internal and External Users | Validated (two group review entries created and verified; Lami and available tenant groups substituted; screenshot PNG and ZIP publication pending) |
| 24 | Configure Privileged Identity Management for Microsoft Entra Roles | Completed (jones eligible assignment created; two-hour activation requested and approved; Activated state verified; assignment removed; no eligible or active assignment remained) |
| 25 | Microsoft Sentinel Kusto Queries for Microsoft Entra Data Sources | Planned |
| 26 | Monitor and Manage Security Posture with Identity Secure Score | Completed (56.64% score reviewed; user-risk Conditional Access policy created and verified in Report-only mode) |

## Evidence publication

- Lab 09 screenshot evidence ZIP prepared locally.
- Lab 09 screenshot index published; PNG binaries still need to be uploaded to GitHub.
- Lab 12 redacted screenshot evidence is published in the lab's `screenshots/` folder; README and evidence checklist updated.
- Lab 17 SAML screenshots were reviewed in the guided conversation; sanitized PNG files still need to be added to the Lab 17 screenshots folder. The recovery-code screenshot must not be published.
- Lab 18 enterprise application screenshots were reviewed in the guided conversation and indexed in the Lab 18 screenshot README; PNG binaries still need to be uploaded to GitHub.
- Lab 19 admin-consent exercise completed; all three screenshot PNGs are now published in the Lab 19 `screenshots/` folder and indexed in its README.
- Lab 20 catalog exercise completed and documented. A 12-image screenshot folder and ZIP archive were prepared locally; the screenshot evidence index is published in GitHub, while the PNG binaries remain local and are not yet committed to the repository.
- Lab 21 Terms of Use exercise validated. The implementation README, screenshot evidence index, and sanitized consent CSV are published. A ZIP containing 17 redacted PNGs and the evidence index is prepared locally; screenshot PNG binaries are pending repository publication.
- Lab 22 external-user lifecycle settings saved and verified as Enabled. Two cropped evidence screenshots and a ZIP archive are prepared locally; PNG binaries remain pending repository publication.
- Lab 23 access review exercise validated with tenant-specific substitutions. Two review entries were created and verified as **Not started**; the evidence index is published, while four cropped PNGs and the ZIP archive are prepared locally and pending binary upload to GitHub.
- Lab 24 PIM role configuration, eligible assignment, two-hour activation, administrator approval, activation-state verification, and assignment removal are documented. Screenshot evidence index is published; PNG binaries and ZIP archive are not claimed as repository uploads.
