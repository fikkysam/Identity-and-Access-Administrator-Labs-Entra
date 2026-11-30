# Lab 21 – Screenshot Evidence

Evidence for **Add Terms of Use and Acceptance Reporting**. The images were redacted to remove tenant-specific account identifiers and personal account details before publication.

| File | Evidence |
|---|---|
| `01-conditional-access-terms-of-use-overview.png` | Conditional Access overview showing the Terms of Use navigation entry. |
| `02-new-terms-of-use-configuration.png` | New Terms of Use configuration and consent-expiry settings. |
| `03-conditional-access-user-inclusion.png` | Jones and Lami included in the Conditional Access user assignment. |
| `04-conditional-access-administrator-exclusion.png` | Administrator account excluded from the policy. |
| `05-conditional-access-use-agreement-grant.png` | Use agreement selected as the grant control. |
| `06-initial-terms-of-use-prompt-lami.png` | Initial Terms of Use prompt presented to Lami. |
| `07-expanded-terms-of-use-document.png` | Expanded Terms of Use document with acceptance controls. |
| `08-initial-terms-of-use-audit-events.png` | Audit events for Terms of Use creation and initial acceptance. |
| `09-terms-of-use-accepted-consent-report.png` | Acceptance report filtered to Accepted, showing Jones and Lami. |
| `10-my-account-organizations-notice.png` | My Account Data and Privacy page showing Organization's notice. |
| `11-my-account-previously-accepted-terms.png` | User-facing view of previously accepted Terms of Use. |
| `12-edit-terms-of-use-settings.png` | Edit Terms of Use settings. |
| `13-update-terms-of-use-version-settings.png` | Update version pane showing Require re-accept enabled. |
| `14-updated-terms-of-use-document-listed.png` | Updated PDF filename displayed under English. |
| `15-terms-must-be-expanded-before-acceptance.png` | Warning requiring users to expand the document before acceptance. |
| `16-jones-updated-terms-acceptance-history.png` | Jones's original and updated acceptance records. |
| `17-jones-updated-terms-audit-event.png` | Successful audit event for Jones's updated acceptance. |

## Additional evidence

The sanitized consent export is available at [`../consent-report-redacted.csv`](../consent-report-redacted.csv). It retains user aliases, decision, timestamps, language, device type, and document filename while omitting user IDs, device IDs, UPNs, and file IDs.

## Evidence notes

- Adele Vance was not available in this tenant; Jones and Lami were used as test identities.
- The initial acceptance report and audit log show successful acceptance by both users.
- The updated document version was added with **Require re-accept** enabled. Jones was prompted again and a second acceptance record and successful audit event were verified.
- Lami's reacceptance after the update was not separately tested.
- The screenshot set has been redacted before publication. Do not add unredacted account identifiers, credentials, access tokens, private keys, or recovery codes.
- The 17 PNG binaries are prepared locally; upload them to this folder to complete repository evidence publication.
