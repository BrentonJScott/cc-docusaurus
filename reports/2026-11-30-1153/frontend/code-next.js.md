# Code check: docs/frontend/next.js.md

- Run timestamp: 2026-11-30-1153
- Doc file: `docs/frontend/next.js.md`
- Doc type: how-to
- Feature and goal: Host a Next.js Application (GOAL: Expect to see the first build in progress on the Deploy tab Builds section)
- Code repo path: `/Users/brentonscott/Documents/Development/cc-site/create-content` (temporary test path)
- Code check: fail

Note: `DOCUMENTED_FEATURES.MD` is in `/Users/brentonscott/Documents/Development/cc-site/`, not the doc repo root. The feature and goal above were taken from the run instructions.

## Claims list

Labels: match, mismatch, outdated, not found.

| # | Heading | Claim | Label | Code reference |
|---|---------|-------|-------|----------------|
| 1 | Prerequisites | Sign up and open your "Personal Team" | not found | Searched create-content for "Personal": no match |
| 2 | Prerequisites | Fork `codecapsules-io/demo-nextjs` on GitHub | not found | Searched create-content for "demo-nextjs": no match (external repo) |
| 3 | Prerequisites | Create a Space to deploy into | match | `pages/create-space/components/space-details-input/space-details-input.component.html:125` ("Create Space") |
| 4 | Prerequisites | Link GitHub so the fork appears in the wizard | not found | Searched create-content for "GitHub": no match |
| 5 | Deploy your Next.js app, step 1 | Click the yellow **+** and select **New Capsule** | not found | "New Capsule" wizard heading at `pages/create-capsule/base-create-capsule.component.html:7`. The yellow **+** control is not in create-content |
| 6 | Step 2 | On **Capsule Details**, the heading | match | `pages/create-capsule/components/create-capsule/create-capsule.component.html:84` |
| 7 | Step 2 | Choose **Backend Capsule** | not found | Type list comes from the API: `pages/create-capsule/components/create-capsule/create-capsule.component.ts:110`. Backend type id `backend` at `create-capsule.component.ts:139`. Display name not in repo |
| 8 | Step 2 | Choose your **Team** | match | `create-capsule.component.html:131` ("Choose a Team") |
| 9 | Step 2 | Choose your **Space** | match | `create-capsule.component.html:143` ("Choose a Space") |
| 10 | Step 2 | Click **Next** | match | `create-capsule.component.html:154-160` |
| 11 | Step 3 | On **Plan**, the breadcrumb | match | `pages/create-backend-capsule/backend-capsule-plan/backend-capsule-plan.component.html:7` ("Plan") |
| 12 | Step 3 | Select **Free** | not found | Plan list rendered by `app-capsule-plan` (`backend-capsule-plan.component.html:39-47`). Component not in create-content. The literal "Free" appears only in `pages/create-frontend-capsule/frontend-capsule-plan/frontend-capsule-plan.component.html:52` |
| 13 | Step 3 | Click **Next** | match | `backend-capsule-plan.component.html:49-54` |
| 14 | Step 4 | On **Configure**, the breadcrumb | match | `pages/create-backend-capsule/backend-capsule-repo/backend-capsule-repo.component.html:9` ("Configure") |
| 15 | Step 4 | Select the **Git Repository** `codecapsules-io/demo-nextjs` | not found | Heading "Connect a Git Repository" at `pages/create-capsule/components/configure-repo/configure-repo.component.html:2`. Repo selector `app-git-repo-select` (`configure-repo.component.html:9-15`) is not in create-content |
| 16 | Step 4 | Select the branch `main` | not found | Branch selector `app-git-branch-select` (`configure-repo.component.html:49-55`) is not in create-content. No default of `main` found |
| 17 | Step 4 | Click **Next** | match | `configure-repo.component.html:83-88` |
| 18 | Step 5 | On **Deploy**, the breadcrumb | match | `pages/create-backend-capsule/backend-capsule-deploy/backend-capsule-deploy.component.html:11` ("Deploy") |
| 19 | Step 5 | Leave **Run Command** empty | match | Label at `backend-capsule-deploy.component.html:40`. Empty allowed: `backend-capsule-deploy.component.ts:104` (`this.runCommand ?? ''`), no required check |
| 20 | Step 5 | Click **Build & Deploy** | mismatch | Button label is **Create Capsule** at `backend-capsule-deploy.component.html:104`. "Build & Deploy" at line 36 is a section heading, not a button |
| 21 | Step 6 | On the capsule **Deploy** tab, open **Builds** | not found | No "Builds" label in create-content. After create, the app navigates to `dash/spaces/<slug>/capsules/<id>/details` (`components/base-deploy-capsule/base-deploy-capsule.component.ts:71-78`) |
| 22 | Step 6 | The first build is in progress or queued | not found | Not in create-content |
| 23 | Troubleshooting | "The Git Repository dropdown is empty" | mismatch | When no repos exist, the dropdown is not rendered. The text "You have not connected any repositories to Code Capsules yet." is shown instead (`configure-repo.component.html:24-26`) |
| 24 | Troubleshooting | Fork missing from granted repositories; Configure Git link | not found | Not in create-content |
| 25 | Troubleshooting | Static export belongs on a Frontend Capsule with static hosting | match | `pages/create-frontend-capsule/frontend-capsule-hosting/frontend-capsule-hosting.component.html:50-59` (Static option) and `:107` (SSR or API routes go to a backend capsule) |

## Tickets

### next.js-code-1
- **Type:** Fix mismatch
- **Title:** Change the Step 5 button name to "Create Capsule."
- **Problem:** Step 5 "Deploy your Next.js app" says: "On **Deploy**, leave **Run Command** empty. Click **Build & Deploy**."
- **Evidence:** `pages/create-backend-capsule/backend-capsule-deploy/backend-capsule-deploy.component.html:103-105` shows the submit button labeled "Create Capsule". Line 36 uses "Build & Deploy" only as a section heading.
- **Change:** In step 5, replace "Click **Build & Deploy**." with "Click **Create Capsule**."
- **Done when:** The button text in the doc matches the label on the Deploy page of the wizard.

### next.js-code-2
- **Type:** Fix mismatch
- **Title:** Match the Git Repository troubleshooting heading to the empty-state message.
- **Problem:** Troubleshooting: "The Git Repository dropdown is empty."
- **Evidence:** `pages/create-capsule/components/configure-repo/configure-repo.component.html:24-26` renders "You have not connected any repositories to Code Capsules yet." in place of the dropdown when there are no repos.
- **Change:** Change the summary to: "The Git Repository list shows 'You have not connected any repositories to Code Capsules yet.'"
- **Done when:** A reviewer with no connected repos sees the same text the summary describes.

### next.js-code-3
- **Type:** Verify claim
- **Title:** Confirm the capsule type is named "Backend Capsule" in the wizard.
- **Problem:** Step 2: "On **Capsule Details**, choose **Backend Capsule**."
- **Evidence:** `pages/create-capsule/components/create-capsule/create-capsule.component.ts:110` loads types from `capsuleService.getCapsuleTypes()`, which is not in create-content. The backend id is `backend` (`create-capsule.component.ts:139`). The heading "Backend" appears at `pages/create-backend-capsule/backend-capsule-plan/backend-capsule-plan.component.html:16`.
- **Change:** None unless the display name differs. If it does, update step 2 to match.
- **Done when:** The Capsule Details dropdown shows the name used in the doc.

### next.js-code-4
- **Type:** Verify claim
- **Title:** Confirm the Free plan is offered for backend capsules.
- **Problem:** Step 3: "On **Plan**, select **Free**."
- **Evidence:** `pages/create-backend-capsule/backend-capsule-plan/backend-capsule-plan.component.html:39-47` uses `app-capsule-plan`, which is not in create-content. The literal "Free" appears only in the frontend plan page (`frontend-capsule-plan.component.html:52`).
- **Change:** None unless the Free plan is missing for the backend type.
- **Done when:** The backend Plan step lists a plan named Free.

### next.js-code-5
- **Type:** Verify claim
- **Title:** Confirm the repo and branch selectors on the Configure step.
- **Problem:** Step 4: select `codecapsules-io/demo-nextjs` and branch `main`.
- **Evidence:** `pages/create-capsule/components/configure-repo/configure-repo.component.html:9-15` (`app-git-repo-select`) and `:49-55` (`app-git-branch-select`). Neither component is in create-content, and no default of `main` was found.
- **Change:** None unless the selectors or default differ.
- **Done when:** The Configure step shows the demo repo in the Git Repository selector and `main` as the branch.

### next.js-code-6
- **Type:** Verify claim
- **Title:** Confirm the yellow + control on the Space page opens New Capsule.
- **Problem:** Step 1: "Click the yellow **+** and select **New Capsule**."
- **Evidence:** "New Capsule" appears at `pages/create-capsule/base-create-capsule.component.html:7` as a wizard heading. The Space page control is not in create-content.
- **Change:** None unless the control differs.
- **Done when:** On the Space page, the yellow + menu offers New Capsule.

### next.js-code-7
- **Type:** Verify claim
- **Title:** Confirm where the first build appears after Build & Deploy.
- **Problem:** Step 6 and the goal: "On the capsule **Deploy** tab, open **Builds**. The first build is in progress or queued."
- **Evidence:** After create, `components/base-deploy-capsule/base-deploy-capsule.component.ts:71-78` navigates to `dash/spaces/<slug>/capsules/<id>/details`, not a Deploy tab. No "Builds" label exists in create-content.
- **Change:** Confirm the Deploy tab and Builds section on the capsule details page. Update step 6 if the landing page or tab name differs.
- **Done when:** After Create Capsule, the reader can open the Deploy tab, see Builds, and find the first build in progress or queued.

### next.js-code-8
- **Type:** Verify claim
- **Title:** Confirm prerequisite names: Personal Team, demo-nextjs fork, GitHub connection.
- **Problem:** Prerequisites: "Open your Personal Team," "Fork codecapsules-io/demo-nextjs," "Link GitHub so the fork appears in the wizard."
- **Evidence:** No match for "Personal Team," "demo-nextjs," or "GitHub" in create-content.
- **Change:** None unless these names or links differ in the product.
- **Done when:** A reviewer confirms each prerequisite name and link against the live product.
