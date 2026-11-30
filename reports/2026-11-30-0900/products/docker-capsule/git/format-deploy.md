# Format report: Deploy a Dockerfile From Git

- **Run:** 2026-11-30-0900
- **Doc file:** `docs/products/docker-capsule/git/deploy.md`
- **Doc type:** How-to guide (`doc_type: how-to`, matches the page)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Deploy a Docker Capsule from Git. Goal (from description): the first build is running in the Builds section of the Deploy tab.
- **Format check:** fail

## Content list (Check 1)

1. `prerequisite`: Account, Space, GitHub connected (cards).
2. `goal`: Open the capsule wizard (step 1, under `## Deploy your Docker capsule from Git`).
3. `goal`: Choose Docker Capsule, Team, Space (step 2). Team and Space unnamed.
4. `goal`: Choose a plan (step 3). No plan named.
5. `goal`: Select Git source, repo, branch (step 4). Repo and branch unnamed; wording "**Git repository**, **Git Repository**" is confusing.
6. `goal`: Set Dockerfile location and build context, Capsule Name (step 5). Name given as "such as `my-docker-app`".
7. `goal`: Click **Create Capsule** (step 6).
8. `goal`: Confirm the first build in **Builds** (step 7).

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | pass | `doc_type: how-to` matches. |
| Check 1: Content | fail | Plan, repository, branch and capsule name not stated exactly. |
| Check 2: Prerequisites | pass | All linked cards. |
| Check 3: Links | pass | All `href`s exist in `docs/shared/`. |
| Check 4: Format and style | fail | "such as `my-docker-app`" (step 5); "select a plan" (step 3); duplicated/unclear field names (step 4); step 6 adds hostname explanation. |

## Tickets

### docker-deploy-1
- **Type:** Format fix
- **Title:** State exact plan, repository, branch and capsule name
- **Problem:** Step 3: "select a plan." Step 4: "select **Git repository**, **Git Repository**, and **Branch**." Step 5: "such as `my-docker-app`."
- **Rule:** `how_to_format.md`, Steps: every value stated exactly; don't write "such as".
- **Change:**
  - [ ] Step 3: name the plan.
  - [ ] Step 4: name the source option, the repository and the branch, using the wizard's real field labels.
  - [ ] Step 5: give one exact Capsule Name, without "such as".
  - [ ] Step 6: drop the hostname explanation or keep to one short sentence.
- **Done when:** No step asks the reader to choose an unstated value.

## Proposed outline

- Frontmatter, import, `# Host Your Dockerfile From Git`, goal sentence.
- `## Prerequisites`: 👤 account, 📦 Space, 🔌 GitHub connected.
- `## Deploy your Docker capsule from Git`: 1. Open the wizard; 2. Choose Docker Capsule (Team, Space); 3. Choose plan (named); 4. Select Git source (repo, branch named); 5. Set build paths (exact name); 6. Create the capsule; 7. Confirm the first build (Builds section shows it in progress).
- `## Troubleshooting`: build fails immediately; Git Repository dropdown empty.
