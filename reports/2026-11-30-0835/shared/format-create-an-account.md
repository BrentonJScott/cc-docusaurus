# Format report: docs/shared/create-an-account.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/shared/create-an-account.md`
- **Doc type:** How-to guide (decided in Step 1; no `doc_type` in frontmatter)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** DOCUMENTED_FEATURES.md not available. No `## Goal` section, so the goal is inferred from the title and description: sign up for Code Capsules and open the Personal Team (expect to see the Personal Team dashboard).
- **Format check:** fail

## Content list

1. (Prerequisites) A GitHub account: prerequisite, links to github.com/signup
2. (Create your account) Sign up with name, email, password: goal
3. (Create your account) Open Personal Team; dashboard shown: goal

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | fail | `doc_type` missing from frontmatter (Add doc type ticket). Page is a single-task How-to. |
| Check 1: Content | pass | Steps reach the goal and end with the dashboard visible. Minor: sign-up page not named. |
| Check 2: Prerequisites | fail | A GitHub account is not needed to sign up for Code Capsules per the steps shown, and its card links to an external site, not a shared page. |
| Check 3: Links | fail | Prerequisite links to `https://github.com/signup`, not a page in `docs/shared/`. |
| Check 4: Format and style | fail | Prerequisite card `href` is not `/docs/shared/<page>`. |

## Tickets

### create-an-account-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version` but no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### create-an-account-2
- **Type:** Format fix
- **Title:** Remove or relink the GitHub account prerequisite.
- **Problem:** `## Prerequisites` card `💻 A GitHub account` with `href: 'https://github.com/signup'`; the steps (sign up with name, email, password) do not use GitHub.
- **Rule:** `how_to_format.md`, Prerequisites: only things needed before step 1; `href` must be a shared page. Check 1: remove.
- **Change:** - [ ] If GitHub is not needed to sign up, remove the card and keep `## Prerequisites` to what is required (or state in the intro; the section is required, so link a valid shared page or confirm with the owner).
  - [ ] If it is needed, link `/docs/shared/create-a-github-account` (see `create-an-account-3`).
  - [ ] Name the sign-up page/button in step 1.
- **Done when:** Card points at `/docs/shared/...` or is removed with justification.

### create-an-account-3
- **Type:** Shared page
- **Title:** Create shared page: create-a-github-account (ticket ID shared-create-a-github-account)
- **Problem:** No shared page exists for signing up for GitHub (no file in `docs/shared/`; no existing ticket in `reports/`). Prerequisite card uses `https://github.com/signup`.
- **Rule:** `FORMAT.MD`, Check 2: shared page ticket; `how_to_format.md`, Prerequisites.
- **Change:** Proposed file `docs/shared/create-a-github-account.md`, slug `/shared/create-a-github-account`. Outline: steps 1. Open github.com and click **Sign up**; 2. Enter email, password, username and verify; ends with the reader signed in to GitHub. Troubleshooting: username taken.
- **Done when:** Page exists and the card in this doc links to `/docs/shared/create-a-github-account`.

This is ticket ID `shared-create-a-github-account`.


## Proposed outline

- Frontmatter (add `doc_type: how-to`), import `DocCardList`
- `# Create a Code Capsules Account` plus description sentence
- `## Prerequisites`: card to `/docs/shared/create-a-github-account` only if GitHub is truly required
- `## Create your account`: 1. **Sign up** (name sign-up page, fields); 2. **Open your Personal Team** (ends with dashboard)
- `## Troubleshooting`: email already in use
