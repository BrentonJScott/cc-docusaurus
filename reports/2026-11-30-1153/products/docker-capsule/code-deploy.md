# Doc vs Code check: deploy

- **Run timestamp:** 2026-11-30-1153
- **Doc file:** `docs/products/docker-capsule/deploy.md`
- **Doc type:** how-to
- **Feature and goal:** Deploy a Docker Capsule (GOAL: Expect to see the capsule wizard steps completed and the capsule created)
- **Code repo path:** `/Users/brentonscott/Documents/Development/cc-site/create-content`
- **Code check: fail**

Notes on the run:
- `DOCUMENTED_FEATURES.md` is not in the doc repo. The feature and goal above come from the run request.
- The git sync step was not run. A `git fetch` was denied by the permission system, so the code repo was read as it is on disk.
- Shared prerequisite pages (`docs/shared/...`) are outside this check. Their labels are listed as claims only.

## Claims list

| # | Heading | Claim | Label | Code reference |
|---|---|---|---|---|
| 1 | Intro | Deploy a Docker Capsule from a Dockerfile in Git | match | `pages/create-docker-capsule/docker-capsule-deploy/docker-capsule-deploy.component.html:53-54` (GIT case, "Build & Deploy") |
| 2 | Intro (also frontmatter `description`) | When you finish, the capsule is created and its first build is running on **Builds** | mismatch | `components/base-deploy-capsule/base-deploy-capsule.component.ts:191-198` navigates to `dash/spaces/:slug/capsules/:id/details`. The string "Builds" is not in the code repo. |
| 3 | Prerequisites | Code Capsules account, "Sign up and open your Personal Team" | not found | Shared page, not in code repo |
| 4 | Prerequisites | A Space, "Create a Space to deploy into" | not found | Shared page, not in code repo |
| 5 | Prerequisites | GitHub connected, "Link GitHub so repos appear in the wizard" | match | `pages/create-capsule/components/configure-repo/configure-repo.component.html:5-15` lists repos; `:24-25` shows empty state |
| 6 | Deploy your Docker Capsule, step 1 | Open your Space. Click **+** and select **New Capsule** | not found (`+` and Space page) | "New Capsule" breadcrumb exists at `pages/create-capsule/components/create-capsule/create-capsule.component.html:8`. The `+` button and Space page are not in the code repo. |
| 7 | Step 2 | Select **Docker Capsule** | not found | Capsule type list comes from the API. Searched code repo for "Docker Capsule": no match. Type id `docker` is used at `pages/create-capsule/components/create-capsule/create-capsule.component.ts:253-255`. |
| 8 | Step 2 | Select your Team and Space. Click **Next** | match | `pages/create-capsule/components/create-capsule/create-capsule.component.html:131-160` ("Choose a Team", "Choose a Space", "Next"); `create-capsule.component.ts:244-256` routes to `new/capsule/docker/plan` |
| 9 | Step 3 | On **Plan**, select a plan. Click **Next** | match | `pages/create-docker-capsule/docker-capsule-plan/docker-capsule-plan.component.html:7` (breadcrumb "Plan"), `:39-51` (plan selector, Next) |
| 10 | Step 4 | On **Source**, select **Git repository** | not found | `pages/create-docker-capsule/docker-capsule-repo/docker-capsule-repo.component.html:36-40` ("Choose a source") uses `app-docker-source-selector`, imported from `@shared/components/docker-source/docker-source-selector/` (not in code repo). The "Git repository" option label cannot be read. |
| 11 | Step 4 | Select your repository | match | `pages/create-capsule/components/configure-repo/configure-repo.component.html:9-14` (`app-git-repo-select`) |
| 12 | Step 4 | Select **Branch** | mismatch | `pages/create-capsule/components/configure-repo/configure-repo.component.html:49` label is "Select a Branch to deploy from" |
| 13 | Step 4 | Click **Next** | match | `configure-repo.component.html:83-88` (Next, `onNextClicked`); `docker-capsule-repo.component.html:44-47` (`navToCapsuleDeploy`) |
| 14 | Step 5 | On **Deploy**, set build paths | match | `docker-capsule-deploy.component.html:11` (breadcrumb "Deploy"), `:53-54` |
| 15 | Step 5 | **Dockerfile location** | match | `docker-capsule-deploy.component.html:58` |
| 16 | Step 5 | **Docker build context** | match | `docker-capsule-deploy.component.html:81` |
| 17 | Step 5 | Enter **Capsule Name** | match | `docker-capsule-deploy.component.html:104` |
| 18 | Step 6 | Click **Create Capsule** | match | `docker-capsule-deploy.component.html:143` |
| 19 | Step 6 | The capsule is created, and its first build starts on **Builds** | mismatch | Same as claim 2: `base-deploy-capsule.component.ts:191-198` navigates to the capsule details page. |

Not claims: the Troubleshooting entry (no product UI label or value) and the card emoji.

## Tickets

### deploy-code-1
- **Type:** Fix mismatch
- **Title:** Change the result to the capsule details page, not Builds.
- **Problem:** Intro (line 15): "When you finish, the capsule is created and its first build is running on **Builds**." Frontmatter `description` (line 5) says the same. Step 6 (line 51): "The capsule is created, and its first build starts on **Builds**."
- **Evidence:** `components/base-deploy-capsule/base-deploy-capsule.component.ts:191-198`. After `capsuleService.create`, the code navigates to `dash/spaces/<space.slug>/capsules/<id>/details`. The code repo has no "Builds" string. The docker post-create page (`pages/create-docker-capsule/docker-capsule-post-create/`, route `docker/configure`) is not reached from the deploy page.
- **Change:** In the intro, the frontmatter `description`, and step 6, replace the Builds result with the capsule's details page. For example: "the capsule is created, and you are taken to its details page." Remove the claim that the first build starts on Builds unless the Builds page is confirmed elsewhere.
- **Done when:** A reviewer confirms the doc's result matches the page the wizard opens after **Create Capsule**, and the doc no longer names Builds as the result.

### deploy-code-2
- **Type:** Fix mismatch
- **Title:** Use the Branch field's label from the wizard.
- **Problem:** Step 4 (line 43): "On **Source**, select **Git repository**, your repository, and **Branch**."
- **Evidence:** `pages/create-capsule/components/configure-repo/configure-repo.component.html:49` labels the field "Select a Branch to deploy from".
- **Change:** In step 4, change **Branch** to **Select a Branch to deploy from**, or describe the field as "the branch select under *Select a Branch to deploy from*."
- **Done when:** The bolded field name in step 4 matches the code label at `configure-repo.component.html:49`.

### deploy-code-3
- **Type:** Verify claim
- **Title:** Confirm the "Git repository" option label in the source selector.
- **Problem:** Step 4 (line 43): "select **Git repository**."
- **Evidence:** Not found in `/Users/brentonscott/Documents/Development/cc-site/create-content`. The Source step uses `app-docker-source-selector` (`pages/create-docker-capsule/docker-capsule-repo/docker-capsule-repo.component.html:37`), imported from `@shared/components/docker-source/docker-source-selector/docker-source-selector.component`. That file is not in this repo.
- **Change:** No doc change yet. Check the option label in the shared docker-source selector component and update step 4 if it differs.
- **Done when:** A reviewer confirms the option text in the source selector matches "Git repository," or the doc is updated to match.

### deploy-code-4
- **Type:** Verify claim
- **Title:** Confirm the "Docker Capsule" type name in the capsule type list.
- **Problem:** Step 2 (line 35): "Select **Docker Capsule**, your Team, and Space."
- **Evidence:** Not found in the code repo. The capsule type list is loaded into `capsuleTypes` in `pages/create-capsule/components/create-capsule/create-capsule.component.html:91-100`, from data outside this repo. The type id `docker` is used at `create-capsule.component.ts:253-255`.
- **Change:** No doc change yet. Confirm the name shown for the `docker` type in the wizard and update step 2 if it differs.
- **Done when:** A reviewer sees the type name in the wizard and it matches **Docker Capsule**, or the doc is updated.

### deploy-code-5
- **Type:** Verify claim
- **Title:** Confirm the Space page's **+** button and "New Capsule" entry.
- **Problem:** Step 1 (line 31): "Open your Space. Click **+** and select **New Capsule**."
- **Evidence:** Not found in the code repo. The "New Capsule" breadcrumb exists at `pages/create-capsule/components/create-capsule/create-capsule.component.html:8`, but the Space page and its `+` control are not in this repo.
- **Change:** No doc change yet. Confirm the `+` control and menu item on the Space page, and update step 1 if they differ.
- **Done when:** A reviewer confirms the Space page shows **+** with a **New Capsule** option, or the doc is updated.

### deploy-code-6
- **Type:** Verify claim
- **Title:** Confirm the prerequisite labels in the shared pages.
- **Problem:** Prerequisites (lines 21-22): "Code Capsules account" ("Sign up and open your Personal Team") and "A Space" ("Create a Space to deploy into").
- **Evidence:** Not found in the code repo. The labels come from shared pages `docs/shared/create-an-account` and `docs/shared/create-a-space`.
- **Change:** No change to this doc yet. Confirm the labels "Personal Team" and "Space" match the wizard and sign-up flow, and update the prerequisite descriptions if they differ.
- **Done when:** A reviewer confirms the shared pages and the wizard use the same names.
