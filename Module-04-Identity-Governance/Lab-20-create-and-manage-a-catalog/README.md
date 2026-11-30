# Lab 20 – Create and Manage a Catalog of Resources in Microsoft Entra Entitlement Management

**Module:** 04 – Identity Governance  
**Status:** Completed  
**Catalog:** Marketing  
**Catalog description:** For marketing department users.

## Objective

Create and manage a catalog in Microsoft Entra Entitlement Management, add resources, delegate catalog ownership, configure a guest-user access review, and retain the catalog.

## Exercise – Catalog management

### Task 1 – Create a catalog

Created the **Marketing** catalog with the following settings:

| Setting | Configured value |
|---|---|
| Name | Marketing |
| Description | For marketing department users. |
| Enabled for users to request | Yes |
| Enabled for external users to request | No |
| Catalog enabled | Yes |

The catalog overview confirmed that Marketing was created and enabled.

### Task 2 – Add resources to the catalog

Added resources to the Marketing catalog. The catalog overview confirmed the following resource counts:

| Resource category | Count |
|---|---:|
| Groups and Teams | 1 |
| Applications | 1 |
| SharePoint sites | 1 |

**SharePoint adaptation:** The requested SharePoint site named **Brand** was not present in the available site picker. Following the Microsoft exercise's instruction to choose any available resource when the named resource is unavailable, selected **All Company**.

The overview confirmed one resource in each of the three categories. The available evidence does not independently identify the exact group and application names selected.

### Task 3 – Add additional catalog owners

The Roles and administrators page showed **Debbie O** assigned the **Catalog owner** role. This existing owner assignment satisfies the additional-owner requirement in the lab; the Microsoft sample user Adele Vance was not available/used in this tenant.

### Task 4 – Edit the catalog

Reviewed the Marketing catalog properties and verified:

- Enabled: **Yes**
- Enabled for external users: **No**

The catalog overview confirmed these values.

### Task 5 – Create access reviews for guest users

Created the access review **Review guest access across Microsoft 365 groups** with the following configuration:

| Setting | Configured value |
|---|---|
| Review type | Teams + Groups |
| Review scope | All Microsoft 365 groups with guest users |
| Scope | Guest users only |
| Reviewers | Group owner(s) / resource owners |
| Duration | 3 days |
| Recurrence | Weekly |
| Start date | November 29, 2026 |
| End | Never |
| Auto apply results to resource | Enabled |
| If reviewers don't respond | Remove access |

The review overview displayed the created review series, weekly recurrence, resource owners as selected reviewers, and a **Not started** status. No groups were listed as reviewed at the time of the screenshot.

The Settings page was subsequently checked and showed **Auto apply results to resource = Enable** and **If reviewers don't respond = Remove access**. The user confirmed saving the settings.

### Task 6 – Delete a catalog

Opened the Delete confirmation for the Marketing catalog, reviewed the warning that deleting the catalog would offboard its onboarded resources, and selected **No** as required by the exercise. The catalog was retained for use in the next lab.

## Validation summary

| Requirement | Result |
|---|---|
| Marketing catalog created | Completed |
| Catalog enabled; external requests disabled | Verified |
| Resources added in Groups and Teams, Applications, and SharePoint sites categories | Verified by catalog counts |
| Additional catalog owner present | Verified – Debbie O |
| Catalog enabled property reviewed | Verified |
| Guest access review created | Verified |
| Auto-apply results enabled | Verified |
| Non-response action set to Remove access | Verified and saved |
| Catalog deletion dialog reviewed and No selected | Completed – user confirmed |

## Adaptations and notes

- **Brand** was not available in the SharePoint site picker. **All Company** was selected as an allowed substitute under the lab's fallback instruction.
- **Debbie O** was already listed as a catalog owner, so no duplicate owner assignment was needed.
- The access review was created as a weekly series with no end date, matching the selected configuration.
- The access review showed **Not started** and **0 groups reviewed** at the time it was inspected. Creation and configuration are validated; no review outcome is claimed.

## Completion checklist

- [x] Create the Marketing catalog.
- [x] Add available resources across the required categories.
- [x] Verify an additional catalog owner.
- [x] Verify the catalog is enabled.
- [x] Create the guest-user access review.
- [x] Enable automatic application of results.
- [x] Set non-response behavior to Remove access and save.
- [x] Review the catalog deletion prompt and select No to retain the catalog.

## Exercise summary

Created and configured the Marketing catalog, added available resources, verified delegated catalog ownership, created a recurring guest-user access review with automatic result application and removal for non-response, and retained the catalog for subsequent exercises.

## Screenshot evidence

See the [screenshots evidence index](./screenshots/README.md). A 12-image screenshot folder and ZIP archive have been prepared locally. The GitHub screenshots folder currently contains the evidence index; the PNG binaries have not yet been committed to GitHub.
