# Format report: back-up-a-mongodb-database

- Run: 2026-11-30-0900
- Doc: docs/shared/back-up-a-mongodb-database.md
- Doc type: How-to guide (`doc_type: how-to`, matches page)
- Template: formats/how_to_format.md
- Feature/goal: shared page (no DOCUMENTED_FEATURES.md). Goal from description: take a manual backup of a MongoDB Capsule.
- Format check: fail

## Content list
1. Sign up for a Code Capsules account - prerequisite - Prerequisites (card)
2. Create a Space - prerequisite - Prerequisites (card)
3. Create a MongoDB Capsule - prerequisite - Prerequisites (card)
4. Open your MongoDB Capsule on the Space - goal - Back up your MongoDB database
5. Open backup options and create a manual backup - goal - Back up your MongoDB database
6. Wait until the backup shows as completed - goal - Back up your MongoDB database
7. Troubleshooting: backup still running - n/a - Troubleshooting

## Check results
| Check | Status | Reason |
|---|---|---|
| Step 1 doc type | pass | `doc_type: how-to` matches |
| Check 1: Content | fail | Step 2 does not name the tab/button; goal values unclear |
| Check 2: Prerequisites | pass | all three linked, targets exist |
| Check 3: Links | pass | create-an-account, create-a-space, create-a-mongodb-capsule exist |
| Check 4: Format and style | pass | sections and card list match template |

## Tickets
### back-up-a-mongodb-database-1
- **Type**: Format fix
- **Title**: State exactly where to create the manual backup
- **Problem**: Step 2 "Create a manual backup" says "Open the capsule's backup options and create a manual backup." No tab, screen name, or button is named. Step 3 "Wait until the backup shows as completed" does not say where the status is shown.
- **Rule**: `how_to_format.md`, Steps: one step per wizard screen, start with the screen name in bold; every value the goal depends on must be stated exactly. Check 1: unclear value.
- **Change**: [ ] Name the tab/screen and button for creating a manual backup, e.g. "On the **<Tab>** tab, click **<Button>**." [ ] Say where the completed status appears in step 3 and what the reader sees.
- **Done when**: each step names its screen and control, and the last step says what is shown when the backup is complete.

## Proposed outline
- Title and description (as now)
- Prerequisites: cards for account, Space, MongoDB Capsule
- Back up your MongoDB database: 1 Open the capsule; 2 Create a manual backup (named tab and button); 3 Confirm the backup (named location and status text)
- Troubleshooting: backup does not complete
