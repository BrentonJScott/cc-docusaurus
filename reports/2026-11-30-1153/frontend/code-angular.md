# Code check: docs/frontend/angular.md

- Run timestamp: 2026-11-30-1153
- Doc file: `docs/frontend/angular.md`
- Doc type: how-to
- Feature and goal: Host an Angular Application (GOAL: Expect to see the first build in progress on the Deploy tab Builds section)
- Code repo path: `/Users/brentonscott/Documents/Development/cc-site/create-content` (temporary test path)
- Code check: fail

Note: `DOCUMENTED_FEATURES.MD` is not in the doc repo. It is at `/Users/brentonscott/Documents/Development/cc-site/DOCUMENTED_FEATURES.MD`. The feature and goal above were taken from the run instructions and match its line 3.

## Claims list

| # | Label | Heading | Claim | Code reference | Result |
|---|---|---|---|---|---|
| 1 | Step | Deploy your Angular app, step 1 | Click the yellow **+** and select **New Capsule** | Not in code repo (Space page) | not found |
| 2 | UI label | Step 2 | Choose **Frontend Capsule** (Capsule Details) | `pages/create-capsule/components/create-capsule/create-capsule.component.html:84, 88-94` ("Capsule Details", "Choose a Capsule"). Type names come from `capsuleTypes` data, not in this repo | not found |
| 3 | UI label | Step 2 | Choose your **Team** and **Space** | `create-capsule.component.html:131` ("Choose a Team"), `:143` ("Choose a Space") | match |
| 4 | UI label | Step 2 | Click **Next** | `create-capsule.component.html:154-160` (button "Next") | match |
| 5 | UI label | Step 3 | On **Hosting**, select **Static** | `pages/create-frontend-capsule/frontend-capsule-hosting/frontend-capsule-hosting.component.html:31-50` ("Hosting", "Static") | match |
| 6 | Result | Step 3 | Click **Next** | `frontend-capsule-hosting.component.html:115-119` | match |
| 7 | Flow | Steps 3-6 | Frontend flow order: Hosting, Plan, Configure, Deploy | `pages/create-capsule/components/create-capsule/create-capsule.component.ts:253` (frontend goes to `hosting`); breadcrumbs in each frontend step html | match |
| 8 | UI label | Step 4 | On **Plan**, select **Free** | `pages/create-frontend-capsule/frontend-capsule-plan/frontend-capsule-plan.component.html:44-49` ("Free"). Shown only when `freeAvailable`, and disabled-looking when `freeExhausted` | match (conditional; doc does not mention the condition) |
| 9 | UI label | Step 4 | Click **Next** | `frontend-capsule-plan.component.html` (about line 117, button "Next") | match |
| 10 | UI label | Step 5 | On **Configure**, select the **Git Repository** `codecapsules-io/demo-angular` | `pages/create-capsule/components/configure-repo/configure-repo.component.html:2` ("Connect a Git Repository"), `:9-14` (`app-git-repo-select`). No field labeled "Git Repository" in code | not found (label) |
| 11 | Value | Step 5 | Branch `main` | `configure-repo.component.html:49` ("Select a Branch to deploy from") | match (value is user input) |
| 12 | Value | Step 5 | Click **Next** | `pages/create-capsule/components/configure-repo/configure-repo.component.html` (button "Next", `onNextClicked()`) | match |
| 13 | UI label | Step 6 | On **Deploy**, set **Build Command** | `pages/create-frontend-capsule/frontend-capsule-deploy/frontend-capsule-deploy.component.html:40, 44` ("Build & Deploy", "Build Command") | match |
| 14 | Command | Step 6 | Build Command `npm run build` | `frontend-capsule-deploy.component.html:61-62` (placeholder "example... npm run build"); sent as `userBuildCommand` (`frontend-capsule-deploy.component.ts:173`) | match (placeholder example) |
| 15 | UI label | Step 6 | Set **Path to static content** | `frontend-capsule-deploy.component.html:65` ("Path to static content"); sent as `userBuildOutputDirectory` (`frontend-capsule-deploy.component.ts:174`) | match |
| 16 | Value | Step 6 | Path `dist/ng4-complete-guide` | `frontend-capsule-deploy.component.html:81` (placeholder "example... dist"). Value depends on demo-angular repo, not in this repo | not found |
| 17 | UI label | Step 6 | Click **Build & Deploy** | `frontend-capsule-deploy.component.html:40` is a section heading "Build & Deploy". The submit control is `app-spinner-button` labeled **Create Capsule** (`frontend-capsule-deploy.component.html:139-144`) | mismatch |
| 18 | UI label | Step 7 | On the capsule **Deploy** tab, open **Builds** | No "Builds" tab or section in this repo. `frontend-capsule-deploy.component.html:13` is only a wizard breadcrumb "Deploy" | not found |
| 19 | Result | Step 7 | First build is in progress or queued | Not in this repo (post-create capsule page) | not found |
| 20 | Prerequisite | Prerequisites | Open your **Personal Team** | No "Personal Team" in this repo | not found |
| 21 | Prerequisite | Prerequisites | Fork `codecapsules-io/demo-angular`; the fork appears in the wizard | Repo name not in this repo. Repo list comes from `app-git-repo-select` | not found |
| 22 | Troubleshooting | The Git Repository dropdown is empty | Dropdown empty when GitHub is not connected; link to Configure Git | `configure-repo.component.html:5-7, 16-25` (repo select only when `repos.length > 0`; otherwise the configure button path) | match (see ticket 4 for wording) |
| 23 | Troubleshooting | The build fails because dist/ng4-complete-guide is missing | Set Path to static content to that folder exactly | `frontend-capsule-deploy.component.html:65-69` (field has no validation) | not found (behavior is in the build, not this repo) |

## Tickets

### 1. Fix mismatch: change the Deploy step button name
- **ID**: `angular-code-1`
- **Type**: Fix mismatch
- **Title**: Change the Deploy step button name from "Build & Deploy" to "Create Capsule".
- **Problem**: `docs/frontend/angular.md`, heading "Deploy your Angular app", step 6 "Set build settings": "...Click **Build & Deploy**."
- **Evidence**: `/Users/brentonscott/Documents/Development/cc-site/create-content/pages/create-frontend-capsule/frontend-capsule-deploy/frontend-capsule-deploy.component.html`, line 40 is the heading "Build & Deploy". Lines 139-144 are the submit button, `<app-spinner-button ...>Create Capsule</app-spinner-button>`.
- **Change**: In step 6, replace **Build & Deploy** with **Create Capsule**. Keep the rest of the step.
- **Done when**: The step names the button the wizard shows on the Deploy step, which is **Create Capsule**, and a reviewer can see it on that screen.

### 2. Verify claim: Builds section on the Deploy tab
- **ID**: `angular-code-2`
- **Type**: Verify claim
- **Title**: Confirm the Deploy tab Builds section shows the first build after create.
- **Problem**: `docs/frontend/angular.md`, heading "Deploy your Angular app", step 7 "Check the build": "...On the capsule **Deploy** tab, open **Builds**. The first build is in progress or queued."
- **Evidence**: `create-content` has no Builds tab or section. The only "Deploy" text is the wizard breadcrumb at `frontend-capsule-deploy.component.html:13`. Searched `cc-site` (excluding node_modules) for "Builds" and found only `DOCUMENTED_FEATURES.MD` and `.bak`.
- **Change**: None until confirmed. Check the capsule page Deploy tab in the app or in its code repo, then fix the step 7 wording to the real tab and section names.
- **Done when**: A reviewer confirms in the app that the capsule's Deploy tab has a Builds section with the first build shown after **Create Capsule**, and the doc names it exactly.

### 3. Verify claim: Frontend Capsule type name
- **ID**: `angular-code-3`
- **Type**: Verify claim
- **Title**: Confirm the capsule type is labeled "Frontend Capsule" in the Capsule Details step.
- **Problem**: `docs/frontend/angular.md`, heading "Deploy your Angular app", step 2 "Choose capsule details": "...choose **Frontend Capsule**, your Team, and your Space."
- **Evidence**: `create-content/pages/create-capsule/components/create-capsule/create-capsule.component.html:88-94` shows the "Choose a Capsule" select bound to `capsuleTypes`. The names come from data outside this repo. The code only checks `capsuleType.id === 'frontend'` (`create-capsule.component.ts:253`).
- **Change**: None until confirmed. If the label is not "Frontend Capsule", change step 2 to the exact label.
- **Done when**: A reviewer sees the Choose a Capsule option in the wizard and confirms its label.

### 4. Verify claim: Git Repository field name and empty-dropdown wording
- **ID**: `angular-code-4`
- **Type**: Verify claim
- **Title**: Confirm the repo field label and the empty-dropdown troubleshooting text match the Configure step.
- **Problem**: `docs/frontend/angular.md`, step 5 "Connect the repository": "...select the **Git Repository** `codecapsules-io/demo-angular`..." and the troubleshooting entry "The Git Repository dropdown is empty".
- **Evidence**: `create-content/pages/create-capsule/components/configure-repo/configure-repo.component.html:2` uses the heading "Connect a Git Repository". Line 9-14 renders `app-git-repo-select` without a visible "Git Repository" label. The empty state is at lines 5-25.
- **Change**: None until confirmed. Use the exact field label and empty-state wording from the Configure step.
- **Done when**: A reviewer sees the Configure step and confirms the label and empty-state text the doc uses.

### 5. Verify claim: Personal Team and demo-angular fork names
- **ID**: `angular-code-5`
- **Type**: Verify claim
- **Title**: Confirm the Personal Team name and the demo-angular fork flow in the prerequisites.
- **Problem**: `docs/frontend/angular.md`, heading "Prerequisites": "Sign up and open your **Personal Team**." and "Fork codecapsules-io/demo-angular on GitHub."
- **Evidence**: No "Personal Team" in `create-content`. The repo name `demo-angular` does not appear in this repo. These come from shared docs and the platform.
- **Change**: None until confirmed.
- **Done when**: A reviewer confirms the team name shown after sign-up and that `codecapsules-io/demo-angular` exists and appears in the Configure step.
