# Lab 23 – Screenshot Evidence

Evidence for **Creating Access Reviews for Internal and External Users**. Screenshots are cropped to the Microsoft Entra admin center work area.

| File | Evidence |
|---|---|
| `01-access-review-reviewer-and-schedule.png` | Reviews configuration showing selected reviewer **Lami**, 3-day duration, recurrence controls, and start date. The screenshot captures the in-progress wizard; annual recurrence is recorded in the implementation notes but is not independently visible in the final list view. |
| `02-access-review-settings.png` | Review settings, including auto-apply, non-response behavior, reviewer decision helpers, justification, and email notifications. |
| `03-access-review-name-and-summary.png` | Review name **Access Review Test** and selected-resource summary before creation. |
| `04-access-review-created-in-portal.png` | Access reviews list showing two created review entries, one for **proj 611 finance** and one for **self service reset password**, both with status **Not started**. |

## Validation notes

- **Alex Wilber** and **Sales and Marketing** were not available in the tenant; **Lami** and the two available groups were used.
- Entra created one review entry per selected group.
- The configured duration was 3 days.
- No review decisions or access removals were performed; the evidence validates review creation only.
