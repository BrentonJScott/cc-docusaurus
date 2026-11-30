# Format report: docs/shared/connect-github.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/shared/connect-github.md`
- **Doc type:** How-to guide (decided in Step 1; no `doc_type` in frontmatter)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** DOCUMENTED_FEATURES.md not available. No `## Goal` section, so the goal is inferred from the title and description: install the Code Capsules GitHub app and grant it access so the fork appears in the wizard's Repository dropdown.
- **Format check:** fail

## Content list

1. (Prerequisites) Code Capsules account: prerequisite
2. (Prerequisites) A forked demo repo: prerequisite
3. (Connect your GitHub account) Install the Code Capsules GitHub app from the wizard: goal
4. (Connect your GitHub account) Grant the app access to the fork; it appears in **Repository** dropdown: goal

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | fail | `doc_type` missing from frontmatter (Add doc type ticket). Page is a single-task How-to. |
| Check 1: Content | fail | Steps are vague: no screen name, button, or access option stated. Page duplicates `configure-git-for-code-capsules.md`. |
| Check 2: Prerequisites | pass | Both prerequisites are cards linking to existing shared pages. |
| Check 3: Links | pass | Both internal links exist. |
| Check 4: Format and style | fail | Steps do not start with the wizard screen name in bold. |

## Tickets

### connect-github-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version` but no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### connect-github-2
- **Type:** Format fix
- **Title:** Make the steps specific and resolve overlap with configure-git-for-code-capsules.
- **Problem:** Steps read "In the capsule wizard, connect GitHub and install the Code Capsules GitHub app" and "Give the app access to your fork". Same task as `configure-git-for-code-capsules.md`; dropdown named **Repository** here and **Git Repository** there.
- **Rule:** `how_to_format.md`, Steps: one step per wizard screen, screen name in bold, exact values.
- **Change:** - [ ] Keep one of the two pages (see `configure-git-for-code-capsules-2`) and update inbound links.
  - [ ] Start each step with "On **<screen>**, ...".
  - [ ] State the exact access option (for example selected repositories and the fork name).
  - [ ] Use the wizard's real dropdown label.
- **Done when:** Steps are unambiguous and only one page covers this goal.


## Proposed outline

- Frontmatter (add `doc_type: how-to`), import `DocCardList`
- `# Connect GitHub to Code Capsules` plus one sentence matching the description
- `## Prerequisites`: cards for account and fork
- `## Connect your GitHub account`: 1. **Install the Code Capsules GitHub app**; 2. **Grant access to your fork** (ends with the fork in the **Repository** dropdown)
- `## Troubleshooting`: fork missing entry
