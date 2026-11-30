# Format report: docs/shared/create-a-space.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/shared/create-a-space.md`
- **Doc type:** How-to guide (decided in Step 1; no `doc_type` in frontmatter)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** DOCUMENTED_FEATURES.md not available. No `## Goal` section, so the goal is inferred from the title and description: create a Space to deploy capsules into (expect the new Space open, ready for capsules).
- **Format check:** pass

## Content list

1. (Prerequisites) Code Capsules account: prerequisite
2. (Create your Space) Create a new Space from the Personal Team dashboard: goal
3. (Create your Space) Name and save; Space opens: goal

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type` missing from frontmatter (Add doc type ticket). Page is a single-task How-to. |
| Check 1: Content | pass | Steps reach the goal and the last step states what the reader sees. Minor: the button label and name value are not specified. |
| Check 2: Prerequisites | pass | Account prerequisite is a card linking to an existing shared page. |
| Check 3: Links | pass | `/docs/shared/create-an-account` exists. |
| Check 4: Format and style | pass | Sections match the template. Only the missing `doc_type` fails. |

## Tickets

### create-a-space-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version` but no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.


