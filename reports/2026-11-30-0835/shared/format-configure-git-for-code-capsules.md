# Format report: docs/shared/configure-git-for-code-capsules.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/shared/configure-git-for-code-capsules.md`
- **Doc type:** How-to guide (decided in Step 1; no `doc_type` in frontmatter)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** DOCUMENTED_FEATURES.md not available. No `## Goal` section, so the goal is inferred from the title and description: connect GitHub to Code Capsules and grant access so the fork appears in the wizard's Git Repository dropdown (expect to see the fork in the dropdown).
- **Format check:** fail

## Content list

1. (Prerequisites) Code Capsules account: prerequisite, under `## Prerequisites`
2. (Prerequisites) Fork a repository: prerequisite, under `## Prerequisites`
3. (Connect your GitHub account) Connect GitHub in the capsule wizard: goal
4. (Connect your GitHub account) Grant access to your fork; it appears in **Git Repository** dropdown: goal

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | fail | `doc_type` missing from frontmatter (Add doc type ticket). Page is a single-task How-to. |
| Check 1: Content | fail | Steps are vague: no screen name, no button, no install/permission value (for example which repositories to select). Page duplicates `connect-github.md`. |
| Check 2: Prerequisites | pass | Both prerequisites are cards linking to existing shared pages. |
| Check 3: Links | pass | `/docs/shared/create-an-account` and `/docs/shared/fork-a-demo-repo` exist. |
| Check 4: Format and style | fail | Steps do not start with the wizard screen name in bold; wizard field is called **Git Repository** here but **Repository** in `connect-github.md`. |

## Tickets

### configure-git-for-code-capsules-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version` but no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### configure-git-for-code-capsules-2
- **Type:** Format fix
- **Title:** Make the steps specific and resolve overlap with connect-github.
- **Problem:** Steps read "In the capsule wizard, connect your GitHub account to Code Capsules" and "Give Code Capsules access to your fork". The page covers the same task as `connect-github.md`, and calls the dropdown **Git Repository** while that page calls it **Repository**.
- **Rule:** `how_to_format.md`, Steps: one step per wizard screen, start with the screen name in bold, state every value exactly.
- **Change:** - [ ] Decide with the owner whether this page or `connect-github.md` is kept; merge them or make the goals clearly different, and update links from other docs.
  - [ ] Start each step with the wizard screen name in bold, such as "On **Repository**, ...".
  - [ ] State the exact button and the exact access option to choose.
  - [ ] Use the dropdown label shown in the wizard consistently.
- **Done when:** A reviewer can follow the steps with no guessing and only one page covers this goal.


## Proposed outline

- Frontmatter (add `doc_type: how-to`), import `DocCardList`
- `# Configure Git for Code Capsules` plus one sentence matching the description
- `## Prerequisites`: cards for account and fork (unchanged)
- `## Connect your GitHub account`: 1. **Connect GitHub** (On **<screen>**, click <button>); 2. **Grant access to your fork** (choose exact option; ends with the fork showing in the dropdown)
- `## Troubleshooting`: dropdown empty entry (unchanged)
