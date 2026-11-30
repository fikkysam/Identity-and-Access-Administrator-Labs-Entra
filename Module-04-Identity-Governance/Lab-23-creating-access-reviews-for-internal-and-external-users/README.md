# Lab 23 – Creating Access Reviews for Internal and External Users

## Objective

Create a recurring internal access review in Microsoft Entra Identity Governance to periodically validate group membership and support removal of unnecessary access.

## Environment

- Microsoft Entra admin center
- Identity Governance → Access reviews
- Tenant test identities: **Lami** (reviewer)
- Selected groups: **proj 611 finance** and **self service reset password**

## Implementation

1. Opened **Identity Governance → Access reviews** and selected **New access review**.
2. Chose the **Resource review** template.
3. Selected **Teams + Groups** and the **Select Teams + groups** review scope.
4. Selected the two available groups: `proj 611 finance` and `self service reset password`.
5. Selected **All users** as the review scope.
6. Selected **Lami** as the reviewer because the Microsoft sample user **Alex Wilber** was not available in the tenant.
7. Configured a 3-day review duration and annual recurrence as directed by the lab.
8. Left the Settings tab at its displayed defaults.
9. Created the review using the name **Access Review Test**.

## Validation and adaptation

- The Access reviews list displayed two newly created review entries, one for each selected group.
- Both entries showed **Not started** after creation.
- The requested **Sales and Marketing** group was not available. The two available groups above were used instead.
- The requested sample reviewer **Alex Wilber** was not available. **Lami** was used instead.
- The final list view confirms the two review objects were created. It does not independently expose the recurrence setting, so annual recurrence is recorded as the wizard configuration rather than as a separately re-verified list property.
- No review decisions, automatic result application, or access removals were performed. This exercise validates review creation only.

## Evidence

See the [screenshot evidence index](./screenshots/README.md). Four cropped screenshots document the reviewer and schedule, settings, review name and summary, and the resulting access-review entries.

## Outcome

**Validated with tenant-specific substitutions.** The implementation and evidence index are published; the four PNG files and ZIP archive are prepared locally and remain pending binary upload to GitHub. The access review creation workflow was executed and the resulting two review entries were verified in Microsoft Entra.
