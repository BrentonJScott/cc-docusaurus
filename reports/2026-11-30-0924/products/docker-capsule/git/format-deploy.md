# Format report: deploy

- **Run timestamp:** 2026-11-30-0924
- **Doc file:** `docs/products/docker-capsule/git/deploy.md`
- **Doc type:** How-to guide (from frontmatter `doc_type: how-to`, which matches what the page does)
- **Template used:** `formats/how_to_format.md`
- **Feature:** How to Deploy a Dockerfile From Git (taken from the doc's frontmatter `title`; this docs site has no `DOCUMENTED_FEATURES.md` entry, so that setup step was skipped)
- **Goal:** Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the first build is running on the Deploy tab Builds section. (taken from the doc's `description`)
- **Format check: fail**

## Content list

| # | Instruction or statement | Label | Current heading |
|---|---|---|---|
| 1 | Have a Code Capsules account (card to `/docs/shared/create-an-account`) | prerequisite | `## Prerequisites` |
| 2 | Have a Space (card to `/docs/shared/create-a-space`) | prerequisite | `## Prerequisites` |
| 3 | Connect GitHub (card to `/docs/shared/connect-github`) | prerequisite | `## Prerequisites` |
| 4 | "Open your Space. Click **+** and select **New Capsule**." | goal | `## Deploy your Docker capsule from Git` (step 1) |
| 5 | "On **Capsule Details**, select **Docker Capsule**, your Team, and Space. Click **Next**." | goal | `## Deploy your Docker capsule from Git` (step 2) |
| 6 | "On **Plan**, select a plan. Click **Next**." | goal | `## Deploy your Docker capsule from Git` (step 3) |
| 7 | "On **Source**, select **Git repository**, **Git Repository**, and **Branch**. Click **Next**." | goal | `## Deploy your Docker capsule from Git` (step 4) |
| 8 | "On **Deploy**, set **Dockerfile location** and **Docker build context** if the Dockerfile is not at the repository root, then enter **Capsule Name**." | goal | `## Deploy your Docker capsule from Git` (step 5) |
| 9 | "Click **Create Capsule**. Code Capsules links the repo and assigns a hostname." | goal | `## Deploy your Docker capsule from Git` (step 6) |
| 10 | "Open the **Builds** section of the **Deploy** tab. The first build for the new capsule is in progress." | goal | `## Deploy your Docker capsule from Git` (step 7) |
| 11 | "The build fails immediately": "Open **Builds** and read the log. Confirm the Dockerfile path and container requirements." | troubleshooting | `## Troubleshooting` |
| 12 | "The Git Repository dropdown is empty": GitHub isn't connected or the repo isn't granted; connect GitHub again and grant access. | troubleshooting | `## Troubleshooting` |

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is present and the page walks through one task to one goal. |
| Check 1: Content (goal steps) | pass | All `goal` instructions are in the steps section, no prerequisites or removable content are in it, and the last step ends with the first build in progress, matching the goal. |
| Check 2: Prerequisites | pass | Account, Space, and GitHub connection are each one card linking to an existing page in `docs/shared/`. |
| Check 3: Links | pass | `/docs/shared/create-an-account`, `/docs/shared/create-a-space`, and `/docs/shared/connect-github` all exist by slug. No images. No live product site links. |
| Check 4: Format and style | fail | The first Troubleshooting entry gives no cause, only fix actions. The frontmatter `title` and the `#` title differ. |

## Tickets

### deploy-1
- **Type:** Format fix
- **Title:** Fix the Troubleshooting entry and match the page title to the frontmatter.
- **Problem:**
  - Under `## Troubleshooting`, the entry `<summary>The build fails immediately</summary>` has the body "Open **Builds** and read the log. Confirm the Dockerfile path and container requirements." It states no cause, only actions.
  - The frontmatter has `title: "How to Deploy a Dockerfile From Git"`, but the `#` title is "Host Your Dockerfile From Git".
- **Rule:**
  - `how_to_format.md`, Troubleshooting: each entry **must** be one `<details>` block whose body is "one or two sentences, the cause and then the fix."
  - `how_to_format.md`, Template: the frontmatter `title` and the `#` title are the same `<Title>`.
- **Change:**
  - [ ] Rewrite the body of "The build fails immediately" as a cause, then the fix, in one or two sentences, for example: "The **Dockerfile location** or **Docker build context** doesn't point to your Dockerfile. Open **Builds**, read the log, and correct the paths on the capsule."
  - [ ] Use the same title in the frontmatter `title` and the `#` heading, for example `Deploy a Dockerfile From Git` in both.
- **Done when:** the first Troubleshooting body names a cause before the fix in at most two sentences, and the frontmatter `title` and the `#` title are identical.

## Proposed outline

- Frontmatter (`slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, `doc_type: how-to`), then `import DocCardList from '@theme/DocCardList';`
- `# Deploy a Dockerfile From Git`
  - Same sentences as the description: deploy a Docker Capsule from a Dockerfile in Git; the first build is running in the **Builds** section of the **Deploy** tab.
- `## Prerequisites`
  - `DocCardList`: 👤 Code Capsules account (`/docs/shared/create-an-account`), 📦 A Space (`/docs/shared/create-a-space`), 🔌 GitHub connected (`/docs/shared/connect-github`)
- `## Deploy your Docker capsule from Git`
  1. **Open the capsule wizard**
  2. **Choose Docker Capsule**
  3. **Choose plan**
  4. **Select Git source**
  5. **Set build paths**
  6. **Create the capsule**
  7. **Confirm the first build** (ends with the first build in progress)
- `## Troubleshooting`
  - `<details>` The build fails immediately: cause (wrong Dockerfile path or build context), then fix
  - `<details>` The Git Repository dropdown is empty: cause, then fix (unchanged)
