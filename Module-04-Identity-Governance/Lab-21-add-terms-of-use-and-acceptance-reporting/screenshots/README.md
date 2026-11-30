# Lab 21 – Screenshot Evidence

Evidence for **Add Terms of Use and Acceptance Reporting**. Images have been redacted to remove tenant-specific account identifiers and personal account details before publication.

| File | Evidence |
|---|---|
| `01-conditional-access-terms-of-use-overview.png` | Conditional Access overview showing the Terms of Use entry in the navigation. |
| `02-new-terms-of-use-configuration.png` | New Terms of Use configuration, including consent expiry settings and the option to create the Conditional Access policy later. |
| `03-conditional-access-user-inclusion.png` | Conditional Access user assignment showing Jones and Lami included. |
| `04-conditional-access-administrator-exclusion.png` | Conditional Access user assignment showing the administrator excluded. |
| `05-conditional-access-use-agreement-grant.png` | Grant controls with Use agreement selected. |
| `06-initial-terms-of-use-prompt-lami.png` | Initial Terms of Use prompt presented to Lami. |
| `07-expanded-terms-of-use-document.png` | Expanded Terms of Use document with the acceptance controls visible. |
| `08-initial-terms-of-use-audit-events.png` | Audit log showing successful Terms of Use creation and initial acceptance events. |
| `09-terms-of-use-accepted-consent-report.png` | Acceptance report filtered to Accepted, showing Jones and Lami. |
| `10-my-account-organizations-notice.png` | My Account Data and Privacy page showing Organization’s notice. |
| `11-my-account-previously-accepted-terms.png` | User-facing view of previously accepted Terms of Use. |
| `12-edit-terms-of-use-settings.png` | Edit Terms of Use settings, including the internal name, expand requirement, and English document. |
| `13-update-terms-of-use-version-settings.png` | Update version pane showing Require re-accept enabled. |
| `14-updated-terms-of-use-document-listed.png` | Updated PDF filename displayed in the English language entry. |
| `15-terms-must-be-expanded-before-acceptance.png` | User-facing warning that the Terms of Use must be expanded before acceptance. |
| `16-jones-updated-terms-acceptance-history.png` | Jones acceptance history showing the original and updated acceptance records. |
| `17-jones-updated-terms-audit-event.png` | Audit log showing a successful updated Terms of Use acceptance by Jones. |

## Additional evidence

- `../consent-report-redacted.csv` is a sanitized copy of the initial consent export. It retains the test-user aliases, acceptance state, timestamps, language, device type, and document filename while omitting user IDs, device IDs, UPNs, and file IDs.

## Evidence notes

- The Microsoft sample account Adele Vance was not present in this tenant. Jones and Lami were used as test users instead.
- The initial acceptance report and audit log show successful acceptance by both Jones and Lami.
- The updated document version was added with **Require re-accept** enabled. Jones was then prompted again and a second acceptance record and successful audit event were verified. Lami's reacceptance after the update was not separately tested.
- The screenshot of the read-before-accept warning demonstrates that users must expand the document before accepting.
- Account identifiers, email addresses, and tenant-specific personal details have been redacted from the published screenshots.
