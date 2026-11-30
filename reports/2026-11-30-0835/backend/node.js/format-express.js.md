# Format report: express.js.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/backend/node.js/express.js.md`
- **Doc type:** How-to guide (not declared in frontmatter)
- **Template:** `formats/how_to_format.md`
- **Feature and goal source:** the doc's `## Goal`-equivalent intro and the earlier report `reports/2026-11-25-0828/backend/node.js/format-express.js.md`. Feature: Host an Express.js Application. Goal: Expect to see capsule building in builds tab.
- **Format check:** pass

## Content list

1. **prerequisite** - Cards: account, fork `demo-express-js`, Space, GitHub connected - `## Prerequisites`
2. **goal** - Click **+**, **New Capsule** - `## Deploy your Express.js app` (step 1)
3. **goal** - **Capsule Details**: Backend Capsule, Team, Space - step 2
4. **goal** - **Plan**: **Basic** - step 3
5. **goal** - **Source Code**: `demo-express-js` fork, `master` - step 4
6. **goal** - **Build and Deploy Settings**: Run Command blank - step 5
7. **goal** - **Create Capsule**; **Builds** tab shows first build in progress - step 6
8. Troubleshooting entries (2) - `## Troubleshooting`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | pass | All goal steps are in the steps section; last step ends with the build in progress on **Builds**, matching the goal. |
| Check 2: Prerequisites | pass | Four cards, each linking an existing `docs/shared/` page. |
| Check 3: Links | pass | `/docs/shared/create-an-account`, `fork-a-demo-repo`, `create-a-space`, `connect-github` all exist. No images. |
| Check 4: Format and style | pass | Sections, headings, step layout and troubleshooting match the template. |

## Tickets

### express.js-1

- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version` but no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** Frontmatter contains `doc_type: how-to`.
