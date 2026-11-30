# Format report: Deploy a Dockerfile From Git

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/docker-capsule/git/deploy.md`
- **Doc type:** How-to guide (no `doc_type` frontmatter; decided in Step 1)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Deploy a Dockerfile From Git. Goal: capsule building in the Builds tab. Source: the doc's intro (no `## Goal` section) and `reports/2026-11-25-0828/products/docker-capsule/git/format-deploy.md`.
- **Format check:** fail

## Content list (Check 1)

1. `goal`: Open the Space; click **+**, **New Capsule** (step 1, under `## Deploy your Docker capsule from Git`).
2. `goal`: On **Capsule Details**, select Docker Capsule, Team, Space (step 2).
3. `goal`: On **Plan**, select a plan (step 3).
4. `goal`: On **Source**, select Git repository, repository, branch (step 4).
5. `goal`: On **Deploy**, set Dockerfile location, build context, Capsule Name (step 5).
6. `goal`: Click **Create Capsule** (step 6).
7. `goal`: Open **Builds** on **Deploy**; first build in progress (step 7).
8. `prerequisite`: Account, Space, GitHub connected (`## Prerequisites`, as cards).
9. `remove`: Troubleshooting "Changes did not save" (this guide saves nothing).

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | fail | `doc_type` missing from frontmatter. |
| Check 1: Content | fail | Plan, repository, branch, and Dockerfile paths have no exact values; step 5 is conditional. |
| Check 2: Prerequisites | pass | Account, Space and GitHub cards link to existing `docs/shared/` pages. |
| Check 3: Links | pass | All three `href`s exist on disk. |
| Check 4: Format and style | fail | Troubleshooting has an entry unrelated to the guide; step 5 does not say to click **Next**. |

## Tickets

### docker-deploy-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### docker-deploy-2
- **Type:** Format fix
- **Title:** State exact plan, repository, branch and Dockerfile values
- **Problem:** Step 3: "select a plan". Step 4: "select **Git repository**, **Git Repository**, and **Branch**". Step 5: "set **Dockerfile location** and **Docker build context** if the Dockerfile is not at the repository root".
- **Rule:** `how_to_format.md`, Steps: every value the goal depends on must be stated exactly; one path, no conditions.
- **Change:**
  - [ ] Step 3: name the plan to select.
  - [ ] Step 4: say which source option to choose, and name the repository and branch (for example, the repo with the Dockerfile and `main`). Rename the duplicated "Git repository" labels to the real field names.
  - [ ] Step 5: state the **Dockerfile location** and **Docker build context** values (defaults `/Dockerfile` and `/`), without "if", and add "Click **Next**".
- **Done when:** No step says "a plan" or "if", and every value is stated.

### docker-deploy-3
- **Type:** Remove content
- **Title:** Remove the unrelated "Changes did not save" entry
- **Problem:** Second `<details>`: "Changes did not save ... confirm you clicked **Save** on the correct section." The guide has no Save step.
- **Rule:** FORMAT.MD Check 1, `remove`; `how_to_format.md`, Troubleshooting.
- **Change:** Delete the entry, and add a deploy-related one if needed (for example, repository dropdown empty).
- **Done when:** Every Troubleshooting entry relates to a step in the guide.

## Proposed outline

- Frontmatter (add `doc_type: how-to`), import, `# Host Your Dockerfile From Git`, goal sentence.
- `## Prerequisites`: 👤 account, 📦 Space, 🔌 GitHub connected.
- `## Deploy your Docker capsule from Git`:
  1. **Open the capsule wizard**.
  2. **Choose Docker Capsule**.
  3. **Choose the plan** (named).
  4. **Select the Git source** (repository and branch named).
  5. **Set build paths** (values, Capsule Name).
  6. **Create the capsule**.
  7. **Confirm the first build**: **Builds** shows it in progress.
- `## Troubleshooting`: The build fails immediately.
