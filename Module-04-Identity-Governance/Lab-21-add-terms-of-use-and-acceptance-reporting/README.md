# Lab 21 – Add Terms of Use and Acceptance Reporting

**Module:** 04 – Identity Governance  
**Status:** Validated – screenshot binaries prepared locally; repository publication pending  
**Terms of Use name:** Use agreement  
**Language:** English  
**Display name:** Oluwafikayo

## Objective

Create a Microsoft Entra Terms of Use policy, enforce user acceptance through Conditional Access, validate the end-user experience, review acceptance reporting and audit events, edit the Terms of Use settings, and test document-version reacceptance.

## Environment and test identities

This exercise was completed in a non-production Microsoft Entra tenant.

- **Jones** and **Lami** were used as test users.
- The Microsoft sample account **Adele Vance** was not available in this tenant, so the implementation used the two available test identities.
- The administrator account was excluded from the user assignment to reduce the risk of administrative lockout.

## Task 1 – Create Terms of Use

Created the Terms of Use policy with the following observed configuration:

| Setting | Configured value |
|---|---|
| Name | Use agreement |
| Initial document | `acceptableusepolicy.pdf` |
| Language | English |
| Display name | Oluwafikayo |
| Require users to expand the terms of use | On |
| Expire consents | On |
| Expiration start date | December 30, 2026 |
| Expiration frequency | Monthly |
| Duration before re-acceptance | Left blank |
| Conditional Access setup | Create Conditional Access policy later |

The policy was created first, with enforcement configured separately through Conditional Access.

## Task 2 – Configure Conditional Access enforcement

Created a Conditional Access policy using the Terms of Use grant control.

| Policy element | Observed configuration |
|---|---|
| Included users | Jones and Lami |
| Excluded users | Administrator account |
| Target resources | All resources |
| Grant control | Use agreement |
| Enforcement validation | Both test users received the Terms of Use prompt |

The policy-creation screenshots show the user scope, administrator exclusion, and **Use agreement** grant control. The final enablement state was not separately captured in the submitted policy screenshots; the end-user prompt and successful acceptance events are retained as the enforcement test evidence.

## Task 3 – Test user acceptance and review reporting

Both test users were presented with the Terms of Use and accepted the agreement.

| Validation | Result |
|---|---|
| Jones initial acceptance | Successful |
| Lami initial acceptance | Successful |
| Terms of Use consent report | Both users listed with decision **Accepted** |
| Audit log – Terms of Use creation | Success |
| Audit log – Jones acceptance | Success |
| Audit log – Lami acceptance | Success |

Downloaded the consent report and prepared a sanitized CSV copy. User IDs, device IDs, UPNs, file IDs, and other tenant-specific identifiers were excluded from the published copy.

## Task 4 – Review the end-user experience

Captured the user-facing Terms of Use prompt and expanded document view. The user experience required the document to be expanded before acceptance.

A separate test produced the message **“Terms of use must be read”** when acceptance was attempted before expanding the document. This validates the **Require users to expand the terms of use** setting.

## Task 5 – Review previously accepted Terms of Use

From the test user's My Account experience, opened **Data and Privacy → Organization's notice** and viewed the previously accepted Terms of Use.

## Task 6 – Edit Terms of Use details

Reviewed the Edit terms of use experience and verified the following settings:

- Internal name: **Use agreement**
- Require users to expand: **On**
- Language: **English (Default)**
- Initial document: **acceptableusepolicy.pdf**
- Display name: **Oluwafikayo**
- Document update action: available

No unrelated settings were changed during this review.

## Task 7 – Update the document version and require reacceptance

Uploaded a new document version under the English language entry.

| Setting | Result |
|---|---|
| Updated document filename | `acceptableusepolicyyyy.pdf` |
| Language | English |
| Display name | Oluwafikayo |
| Require re-accept | On |

After the update, Jones was prompted to review and accept the Terms of Use again. The user-facing acceptance history showed two records for Jones: the original acceptance and the updated acceptance. A subsequent audit-log entry recorded **Accept Terms Of Use – Success** for Jones.

**Scope note:** Lami's initial acceptance was verified, but Lami's reacceptance after the document update was not separately tested.

## Validation summary

| Requirement | Result |
|---|---|
| Create Terms of Use | Verified |
| Configure consent expiration | Verified in creation settings |
| Configure Conditional Access user scope | Verified – Jones and Lami included |
| Exclude administrator account | Verified |
| Select Use agreement grant control | Verified |
| Present Terms of Use to test users | Observed for Jones and Lami |
| Record initial acceptance | Verified for both users |
| Review acceptance report | Verified – two accepted users |
| Review audit logs | Verified – creation and initial acceptance events succeeded |
| Review My Account organization notice | Verified |
| Require document expansion before acceptance | Verified |
| Upload updated document version | Verified |
| Require reacceptance after update | Verified for Jones |
| Verify updated acceptance in audit logs | Verified for Jones |

## Adaptations and limitations

- **Adele Vance** was unavailable in the tenant; **Jones** and **Lami** were used as test users instead.
- The administrator account was excluded from the Conditional Access assignment.
- The final enablement state of the Conditional Access policy was not separately captured in the policy-creation screenshots. The user-facing prompt and successful acceptance events were observed during testing.
- The updated-version reacceptance test was completed with Jones. Lami's reacceptance after the update was not separately tested.
- No declined-consent scenario or mobile-device scenario is claimed.
- The consent CSV and screenshots prepared for publication have been redacted to remove account identifiers and tenant-specific personal details.

## Completion checklist

- [x] Create the Terms of Use policy.
- [x] Configure Conditional Access user assignments and exclusions.
- [x] Select the Terms of Use grant control.
- [x] Validate initial acceptance with Jones and Lami.
- [x] Review the acceptance report and download the consent export.
- [x] Review Terms of Use audit events.
- [x] Verify the user-facing prompt and document-expansion requirement.
- [x] Review the previously accepted Terms of Use in My Account.
- [x] Review editable Terms of Use settings.
- [x] Upload an updated document version with reacceptance enabled.
- [x] Verify Jones's updated acceptance and audit event.
- [ ] Publish the 17 redacted screenshot PNGs to this repository.

## Exercise summary

Created and configured a Terms of Use policy, integrated it with Conditional Access, validated acceptance by two tenant test users, reviewed consent reporting and audit logs, inspected the My Account experience, and tested document-version reacceptance with Jones. The implementation and validation are complete; publication of the screenshot PNG binaries remains outstanding.

## Screenshot evidence

See the [screenshot evidence index](./screenshots/README.md). The 17 redacted PNGs and a ZIP archive have been prepared locally. The PNG binaries still need to be uploaded to the repository before the lab can be marked **Completed** under this repository's evidence-publication policy.
