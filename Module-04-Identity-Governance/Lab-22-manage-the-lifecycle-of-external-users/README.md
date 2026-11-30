# Lab 22 – Manage the Lifecycle of External Users in Microsoft Entra Identity Governance Settings

**Module:** 04 – Identity Governance  
**Status:** Validated – configuration saved and verified; screenshot PNG publication pending  
**Portal:** Microsoft Entra admin center → Identity Governance → Control configurations

## Objective

Review and configure the lifecycle settings that determine what happens to external users invited through an access-package request after they lose their last access-package assignment.

## Task 1 – Manage the lifecycle of external users

Opened **Identity Governance → Control configurations → Lifecycle of external users → View settings** and configured the following:

| Setting | Configured value |
|---|---|
| Remove external user | Enabled |
| Block external user from signing in to directory | Enabled |
| Number of days before removing external user from directory | 0 |

The configuration was saved. The Control configurations overview then displayed the **Lifecycle of external users** card with status **Enabled**.

## Validation

| Validation item | Result |
|---|---|
| Remove external user selected | Verified |
| Block external user from signing in selected | Verified |
| Removal delay set to 0 days | Verified |
| Settings saved | Verified by return to Control configurations overview |
| Lifecycle of external users card shows Enabled | Verified |

## Operational behavior and scope

The configured policy applies to external users who were added to the directory through an access-package request and subsequently lose their last access-package assignment. With both controls enabled and the delay set to zero, the configured behavior is to block sign-in and remove the eligible external user immediately after the last assignment ends.

This exercise validated the tenant-level lifecycle configuration. It did **not** deliberately expire or remove a real guest user's final access-package assignment, nor did it perform an actual guest-account deletion. Entitlement Management's documented scope limitations for users invited outside of access-package assignments still apply.

## Security considerations

- Blocking sign-in prevents the external user from requesting additional access packages while blocked.
- A zero-day removal delay is an aggressive cleanup setting. Confirm that external users will not need to request further access before applying this behavior in production.
- Removal behavior is limited to eligible external accounts invited through Entitlement Management; pre-existing guest accounts are not automatically removed by this setting.

## Completion checklist

- [x] Open Lifecycle of external users settings.
- [x] Enable Remove external user.
- [x] Enable Block external user from signing in to directory.
- [x] Set the removal delay to 0 days.
- [x] Save the configuration.
- [x] Verify the lifecycle configuration card displays Enabled.
- [ ] Publish the two redacted screenshot PNGs to this repository.

## Exercise summary

Configured and saved Microsoft Entra Identity Governance external-user lifecycle controls. Both removal and sign-in blocking are enabled, with a zero-day removal delay. The portal confirmed that the lifecycle configuration is Enabled. The configuration and validation are complete; publication of screenshot PNG binaries remains outstanding under the repository's evidence-publication standard.

## Screenshot evidence

See the [screenshot evidence index](./screenshots/README.md). Two cropped evidence screenshots and a ZIP archive have been prepared locally. The PNG binaries are not yet committed to this repository.
