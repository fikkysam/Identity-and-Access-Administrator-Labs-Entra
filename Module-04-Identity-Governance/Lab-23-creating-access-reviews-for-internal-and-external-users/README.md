# Lab 23 – Creating Access Reviews for Internal and External Users

Evidence for **Creating Access Reviews for Internal and External Users**. Screenshots are cropped to the Microsoft Entra admin center work area.

| File | Evidence |
|---|---|
| `01-access-review-reviewer-and-schedule.png` | Reviews configuration showing the selected reviewer (Lami), review duration, recurrence controls, and start date. The screenshot captures the in-progress wizard; the final recurrence selection is not independently visible in the final list view. |
| `02-access-review-settings.png` | Review settings, including auto-apply, non-response behavior, reviewer decision helpers, justification, and email notifications. |
| `03-access-review-name-and-summary.png` | Review name `Access Review Test` and the selected resource summary before creation. |
| `04-access-review-created-in-portal.png` | Access reviews list showing two created review entries, one for `proj 611 finance` and one for `self service reset password`, both with status `Not started`. |

## Validation notes

- The Microsoft sample reviewer **Alex Wilber** was not available, so **Lami** was used as the selected reviewer.
- The requested **Sales and Marketing** group was not available. The two available groups selected in the tenant were `proj 611 finance` and `self service reset password`; Entra created one review entry for each selected group.
- The created review entries are visible in the portal and show `Not started`.
- The configured duration was 3 days. The wizard was set up for annual recurrence per the lab procedure, but the final list view does not expose the recurrence value, so that setting is not claimed as independently re-verified after creation.
- No review decisions or access removals were performed; this exercise validated review creation only.


## Completion

**Status: Completed.** Two access review entries were created and verified in Microsoft Entra, and all four evidence PNG screenshots are published at the lab folder root. The screenshots subfolder contains the evidence index. The reviews remained Not started; no review decisions or access removals were performed, as the completed exercise scope was review creation and validation.
