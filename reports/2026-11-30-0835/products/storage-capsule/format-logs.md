# Format report: View Logs for a Persistent Storage Capsule

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/storage-capsule/logs.md`
- **Doc type:** How-to guide (no `doc_type` frontmatter; decided in Step 1)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** View logs for a Persistent Storage Capsule. Goal: capsule, build and access log streams visible on the Logs tab. Source: the doc's intro (no `## Goal` section) and `reports/2026-11-25-0828/products/storage-capsule/format-logs.md`.
- **Format check:** fail

## Content list (Check 1)

1. `goal`: Select the Persistent Storage Capsule on the Space dashboard (step 1, under `## View your Persistent Storage logs`).
2. `goal`: Click the **Logs** tab (step 2).
3. `goal`: Open **Capsule logs**, **Build logs** or **Access logs**; latest entries show (step 3).
4. `prerequisite`: Account and a Space (cards). An existing Persistent Storage Capsule is needed but not listed.

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | fail | `doc_type` missing from frontmatter. |
| Check 1: Content | pass | All steps are goal steps; the last step ends with the entries visible. |
| Check 2: Prerequisites | fail | The existing Persistent Storage Capsule prerequisite is missing. |
| Check 3: Links | pass | Both `href`s exist on disk. |
| Check 4: Format and style | pass | Sections and step format follow the template. |

## Tickets

### storage-logs-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### storage-logs-2
- **Type:** Move to prerequisites
- **Title:** Add an existing Persistent Storage Capsule prerequisite card
- **Problem:** `## Prerequisites` lists only the account and a Space.
- **Rule:** FORMAT.MD Check 2.
- **Change:** Add a `🛠️ Persistent Storage Capsule` card linking to `/docs/shared/create-a-persistent-storage-capsule`.
- **Done when:** The card exists and its target exists.

### shared-create-a-persistent-storage-capsule
- **Type:** Shared page
- **Title:** Create a shared page for creating a Persistent Storage Capsule
- **Problem:** No `docs/shared/create-a-persistent-storage-capsule.md`, and no deploy guide in `docs/products/storage-capsule/`. No existing ticket in `reports/` (grep of all run folders).
- **Rule:** FORMAT.MD Check 2.
- **Change:** Create `docs/shared/create-a-persistent-storage-capsule.md`, slug `/shared/create-a-persistent-storage-capsule`. Outline: open the capsule wizard in a Space; choose Persistent Storage Capsule, Team, Space; plan; create the capsule; confirm it is running.
- **Done when:** The page exists and the card links to it.

## Proposed outline

Doc otherwise passes; only the doc type and prerequisite tickets apply.
