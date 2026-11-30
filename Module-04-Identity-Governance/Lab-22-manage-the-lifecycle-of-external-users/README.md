# Lab 22 – Manage the Lifecycle of External Users

Evidence for **Manage the Lifecycle of External Users in Microsoft Entra Identity Governance Settings**. Screenshots are cropped to the relevant Entra admin center content and exclude browser profile details and the desktop taskbar.

| File | Evidence |
|---|---|
| `01-external-user-lifecycle-settings.png` | Lifecycle of external users settings showing **Remove external user** enabled, **Block external user from signing in to directory** enabled, and the removal delay set to **0 days**. |
| `02-external-user-lifecycle-enabled.png` | Identity Governance → Control configurations overview showing **Lifecycle of external users — Enabled** after saving. |

## Validation notes

- The settings pane was configured with both lifecycle options selected and the removal delay set to zero days.
- After saving, the Control configurations overview displayed the lifecycle card as **Enabled**.
- This validates the tenant-level configuration. No external guest account was actually allowed to lose its final access-package assignment, blocked, or deleted as part of this configuration exercise.


## Completion

**Status: Completed.** Both lifecycle controls were enabled, the removal delay was set to zero days, the saved configuration was verified as Enabled, and both evidence PNG screenshots are published at the lab folder root. The screenshots subfolder contains the evidence index. The exercise validates configuration; it does not claim a real guest deletion or sign-in block event.
