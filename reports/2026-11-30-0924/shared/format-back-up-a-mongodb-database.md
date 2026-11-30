# Format report: back-up-a-mongodb-database

- **Run:** 2026-11-30-0924
- **Doc:** `docs/shared/back-up-a-mongodb-database.md`
- **Doc type:** How-to guide (from frontmatter `doc_type: how-to`, which matches the page: one task to one goal)
- **Template:** `formats/how_to_format.md` (with `formats/writing_style.md`)
- **Feature:** Back up a MongoDB database (from the doc's title, "How to Back Up a MongoDB Database")
- **Goal:** Take a manual backup of a MongoDB Capsule so you can restore it if a change goes wrong (from the doc's `description`)
- **Note:** This docs site has no `DOCUMENTED_FEATURES.md` entry for its docs, so the feature and goal are taken from the doc itself.
- **Format check: pass**

The doc breaks no rule marked **must** in `how_to_format.md`, so it passes. Check 4 recorded rules the doc breaks that aren't marked **must**; per the ground rule "Every finding becomes a ticket", they're raised as one **Format fix** ticket below.

## Content list

| # | Instruction or statement | Label | Current heading |
|---|---|---|---|
| 1 | "Take a manual backup of a MongoDB Capsule so you can restore it if a change goes wrong." | description (goal statement, not an instruction) | `# Back Up Your MongoDB Database` |
| 2 | Card "👤 Code Capsules account": "Sign up and open your Personal Team." → `/docs/shared/create-an-account` | `prerequisite` | `## Prerequisites` |
| 3 | Card "📦 A Space": "Create a Space to deploy into." → `/docs/shared/create-a-space` | `prerequisite` | `## Prerequisites` |
| 4 | Card "🛠️ MongoDB Capsule": "Create the Capsule first." → `/docs/shared/create-a-mongodb-capsule` | `prerequisite` | `## Prerequisites` |
| 5 | **Open the capsule**: "On your **Space**, open your MongoDB Capsule." | `goal` | `## Back up your MongoDB database` |
| 6 | **Create a manual backup**: "Open the capsule's backup options and create a manual backup." | `goal` | `## Back up your MongoDB database` |
| 7 | **Confirm the backup**: "Wait until the backup shows as completed." | `goal` | `## Back up your MongoDB database` |
| 8 | "The backup does not complete": "The backup is still running. Wait a few minutes and check its status again." | troubleshooting entry (not a step) | `## Troubleshooting` |

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is present and matches the page. No mixed types. |
| Check 1: Content (goal steps) | pass | All `goal` instructions are in the steps section, no `prerequisite` or `remove` instruction is in it, and the last step ends with the reader seeing the backup completed. |
| Check 2: Prerequisites | pass | All three prerequisites are cards in one `DocCardList`, each linking to a shared page that exists. Nothing is explained on the page. |
| Check 3: Links | pass | `/docs/shared/create-an-account`, `/docs/shared/create-a-space` and `/docs/shared/create-a-mongodb-capsule` all exist in `docs/shared/` with matching slugs. No images. No live-site links. |
| Check 4: Format and style | pass | Sections, headings, step list, cards and `<details>` block follow every **must** rule. Steps 2 and 3 break non-**must** rules on naming screens and UI labels (ticket `back-up-a-mongodb-database-1`). |

## Tickets

### back-up-a-mongodb-database-1

- **ID:** back-up-a-mongodb-database-1
- **Type:** Format fix
- **Title:** Name the backup screen and controls in the steps.
- **Problem:** Under `## Back up your MongoDB database`, step 2 **Create a manual backup** says "Open the capsule's backup options and create a manual backup." It doesn't name the screen or the control, and it combines opening a screen with an action on it. Step 3 **Confirm the backup** says "Wait until the backup shows as completed." It doesn't name the screen or the status label the reader sees.
- **Rule:** `how_to_format.md`, Steps: "Each step is one action or one screen. If the step happens on a page or screen with a visible name, name it in bold." `writing_style.md`, Words: "Put UI labels in bold, exactly as they appear on screen."
- **Change:**
  - [ ] Split step 2 into two steps: one that opens the capsule's backups screen, naming its tab in bold, and one that creates the backup, naming the button in bold. Confirm the exact labels against the dashboard. The PostgreSQL backup guide (`docs/products/database-capsule/postgresql/backups.md`) uses the **Backups** tab and the **Create backup** button.
  - [ ] In the last step, name the screen and the status label in bold exactly as shown, so it ends with the reader seeing the completed backup on that screen.
- **Done when:** Every step that happens on a named screen names it in bold, each button and status is in bold with its on-screen text, step 2's two actions are separate steps, and the last step still ends with the reader seeing the completed backup.

## Proposed outline

Not required: the doc passes the format check.
