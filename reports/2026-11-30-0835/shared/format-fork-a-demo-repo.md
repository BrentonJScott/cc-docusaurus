# Format report: docs/shared/fork-a-demo-repo.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/shared/fork-a-demo-repo.md`
- **Doc type:** How-to guide (decided in Step 1; no `doc_type` in frontmatter)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** DOCUMENTED_FEATURES.md not available. No `## Goal` section, so the goal is inferred from the title and description: fork a Code Capsules demo repo into the reader's GitHub account (expect to see the fork under their account).
- **Format check:** fail

## Content list

1. (Prerequisites) A GitHub account: prerequisite, links to github.com/signup
2. (Fork your demo repo) Open the demo repository named in the calling guide: goal
3. (Fork your demo repo) Click **Fork**; GitHub opens the copy: goal

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | fail | `doc_type` missing from frontmatter (Add doc type ticket). Page is a single-task How-to. |
| Check 1: Content | fail | Step 1 says "such as `codecapsules-io/demo-html`", an example instead of an exact value; the repo depends on the calling guide. |
| Check 2: Prerequisites | fail | Prerequisite card links to `https://github.com/signup`, not a shared page. |
| Check 3: Links | fail | External prerequisite link. |
| Check 4: Format and style | fail | Prerequisite card `href` is not `/docs/shared/<page>`; "such as" value breaks the exact-value rule. |

## Tickets

### fork-a-demo-repo-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version` but no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### fork-a-demo-repo-2
- **Type:** Format fix
- **Title:** State exact values and relink prerequisite.
- **Problem:** Step 1: "open the demo repository named in the guide you're following, such as `codecapsules-io/demo-html`." Prerequisite `href: 'https://github.com/signup'`.
- **Rule:** `how_to_format.md`, Steps: state every value exactly, no "such as"; Prerequisites: `href` is a shared page.
- **Change:** - [ ] Replace the "such as" example with a stated repository URL pattern (for example `https://github.com/codecapsules-io/<demo-repo-name>`) and say where the calling guide gives the name.
  - [ ] Link the GitHub account card to `/docs/shared/create-a-github-account`.
- **Done when:** No example-only values remain and the prerequisite link is a shared page.

### fork-a-demo-repo-3
- **Type:** Shared page
- **Title:** Create shared page: create-a-github-account (ticket ID shared-create-a-github-account)
- **Problem:** No shared page exists for signing up for GitHub (no file in `docs/shared/`; no existing ticket in `reports/`). Prerequisite card uses `https://github.com/signup`.
- **Rule:** `FORMAT.MD`, Check 2: shared page ticket; `how_to_format.md`, Prerequisites.
- **Change:** Proposed file `docs/shared/create-a-github-account.md`, slug `/shared/create-a-github-account`. Outline: steps 1. Open github.com and click **Sign up**; 2. Enter email, password, username and verify; ends with the reader signed in to GitHub. Troubleshooting: username taken.
- **Done when:** Page exists and the card in this doc links to `/docs/shared/create-a-github-account`.

This is ticket ID `shared-create-a-github-account`.


## Proposed outline

- Frontmatter (add `doc_type: how-to`), import `DocCardList`
- `# Fork a Demo Repository` plus description sentence
- `## Prerequisites`: card to `/docs/shared/create-a-github-account`
- `## Fork your demo repo`: 1. **Open the demo repository** (exact URL pattern); 2. **Fork it** (ends with the fork under the reader's account)
- `## Troubleshooting`: already forked
