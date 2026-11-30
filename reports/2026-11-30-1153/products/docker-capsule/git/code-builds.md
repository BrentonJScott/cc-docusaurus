# Code check: builds.md

- Run timestamp: 2026-11-30-1153
- Doc file: `docs/products/docker-capsule/git/builds.md`
- Doc type: how-to
- Feature and goal: Build and Auto-Deploy a Dockerfile From Git (GOAL: Expect a new build to start from the repository when a build is triggered)
- Code repo path: `/Users/brentonscott/Documents/Development/cc-site/create-content` (temporary test path)
- Code check: fail

Scope note: the code repo holds the Docker capsule creation wizard only. The existing-capsule screens the doc describes (Deploy, Config and Builds tabs, auto-deploy toggle, build trigger and build log) are not in this repo, so those claims are `not found` here.

## Claims list

Code paths are relative to `pages/create-docker-capsule/` in the code repo unless shown otherwise.

1. (Intro, description) "When a build is triggered, a new build of your Docker Capsule starts from your Git repository." Label: `not found`. Evidence: the manifest sends the repo and branch (`sources/git-docker-create-source.ts:15-24`, `docker-capsule-deploy/docker-capsule-deploy.component.ts:118-127`). No build-trigger logic found.
2. (Prerequisites) "Code Capsules account", "Sign up and open your Personal Team." Label: `not found`. No "Personal Team" text found.
3. (Prerequisites) "A Space", "Create a Space to deploy into." Label: `match`. Evidence: `docker-capsule-deploy/docker-capsule-deploy.component.ts:93` redirects to New Capsule if no space is set.
4. (Prerequisites) "Git provider connected", "Connect the account that holds your repository." Label: `match`. Evidence: `pages/create-capsule/components/configure-repo/configure-repo.component.html:2` ("Connect a Git Repository").
5. (Prerequisites) "Docker Capsule", "Create the Capsule first." Label: `match`. Evidence: the wizard submit button is "Create Capsule" (`docker-capsule-deploy/docker-capsule-deploy.component.html:143`).
6. (Manage your Docker builds, step 1) "Enable auto-deploy", toggle the switch in the **Auto Build & Deploy** section of the **Deploy** tab. Label: `not found`. No "Auto Build & Deploy" text or auto-deploy setting found.
7. (Manage your Docker builds, step 1) "pushes to the linked branch start a new build." Label: `not found`. No push or webhook trigger found.
8. (Manage your Docker builds, step 2) "Trigger a manual build", open the **Deploy** tab, click **Build & Deploy**, then confirm. Label: `not found`. The wizard has a "Build & Deploy" heading (`docker-capsule-deploy.component.html:54`), but no such button and no confirm step.
9. (Manage your Docker builds, step 3) "Set the Docker File path", set **Docker File** on the **Config** tab. Label: `mismatch`. Evidence: the wizard labels this field "Dockerfile location" (`docker-capsule-deploy.component.html:58`).
10. (Manage your Docker builds, step 3) **Docker Build Context** on the **Config** tab. Label: `match` (wording matches apart from capitalization). Evidence: "Docker build context" (`docker-capsule-deploy.component.html:82`).
11. (Manage your Docker builds, step 3) The **Config** tab. Label: `not found`. Only a lowercase "capsule config tab" mention (`docker-capsule-post-create/docker-capsule-post-create.component.html:36`).
12. (Manage your Docker builds, step 3) Dockerfile default at repository root. Label: `match`. Evidence: default `/Dockerfile` with empty path (`docker-capsule-deploy.component.ts:54-56, 134-136`).
13. (Manage your Docker builds, step 3) "Changing either one starts a new build." Label: `not found`. `onDockerfilePathChanged` and `onDockerContextPathChanged` only set URL params (`docker-capsule-deploy.component.ts:133-144`).
14. (Manage your Docker builds, step 4) Open the **Builds** tab to follow the build log. Label: `not found`.
15. (Manage your Docker builds, step 4) "The new build from your repository is in progress." Label: `not found`.
16. (Troubleshooting, Build fails immediately) "Confirm a repository is linked to the capsule." Label: `match`. Evidence: `sources/git-docker-create-source.ts:14` (complete only with repo and branch) and `docker-capsule-deploy.component.ts:98`.
17. (Troubleshooting, Build fails immediately) "Check that the linked branch exists and contains your Dockerfile." Label: `not found`. No Dockerfile existence check found. Branch selection is at `pages/create-capsule/components/configure-repo/configure-repo.component.ts:237`.
18. (Troubleshooting, Docker build errors) Read the build log in the **Builds** tab, verify **Docker File** and **Docker Build Context** on the **Config** tab. Label: `not found` (Builds and Config tabs). Field labels covered by claims 9 and 10.
19. (Troubleshooting, Docker build errors) `docker build -f <dockerfile-path> <context-path>`. Label: `not found`. No code runs or documents this command.
20. (Troubleshooting, Missing files in build context) A Dockerfile referencing files outside the build context fails; check the build context on the **Config** tab. Label: `not found`.
21. (Troubleshooting, Auto-deploy not triggering) Verify **Auto Build & Deploy** is on in the **Deploy** tab and that the push went to the linked branch. Label: `not found` (see claims 6 and 7).
22. (Troubleshooting, build succeeds but app fails at runtime) Links to Logs and Container requirements. Label: `not found`. Neither page is in this repo.

## Tickets

### builds-code-1
- Type: Fix mismatch
- Title: Change "Docker File" to "Dockerfile location" in the Manage your Docker builds steps.
- Problem: Step 3 heading "Set the Docker File path" and the text "set **Docker File** and **Docker Build Context** on the **Config** tab" (claim 9).
- Evidence: `pages/create-docker-capsule/docker-capsule-deploy/docker-capsule-deploy.component.html:58` labels the field "Dockerfile location".
- Change: Rename the field label in step 3 (and its heading) to match the UI label. Confirm the Config tab uses the same label, because that screen is not in this repo.
- Done when: Step 3 names the field with the exact label shown in the product, and a reviewer confirms that label on the Config tab.

### builds-code-2
- Type: Verify claim
- Title: Verify the auto-deploy toggle and its push trigger.
- Problem: Step 1 "Enable auto-deploy" and the troubleshooting entry "Auto-deploy not triggering" say the **Auto Build & Deploy** switch is in the **Deploy** tab and that pushes to the linked branch start a new build (claims 6, 7, 21).
- Evidence: No auto-deploy setting or push trigger in `/Users/brentonscott/Documents/Development/cc-site/create-content`.
- Change: None until verified. If the toggle or label differs, raise a Fix mismatch ticket.
- Done when: A reviewer confirms in the product that the Deploy tab has an "Auto Build & Deploy" switch and that a push to the linked branch starts a build.

### builds-code-3
- Type: Verify claim
- Title: Verify the manual build button and confirm step.
- Problem: Step 2 says to open the **Deploy** tab, click **Build & Deploy**, then confirm (claim 8).
- Evidence: The wizard has a "Build & Deploy" heading (`docker-capsule-deploy.component.html:54`) but its submit button is "Create Capsule" (`:143`) and there is no confirm step.
- Change: None until verified. Then update step 2 to the real button label and steps.
- Done when: A reviewer confirms the button label and whether a confirm dialog appears on the Deploy tab.

### builds-code-4
- Type: Verify claim
- Title: Verify that Config tab edits start a new build and that the tab exists.
- Problem: Step 3 says the **Config** tab holds Docker File and Docker Build Context, and that "Changing either one starts a new build" (claims 11, 13).
- Evidence: `docker-capsule-deploy.component.ts:133-144` only sets URL params. The Config tab is not in this repo.
- Change: None until verified. If editing does not start a build, remove or rewrite that sentence.
- Done when: A reviewer edits each field on the Config tab and confirms whether a new build starts.

### builds-code-5
- Type: Verify claim
- Title: Verify the Builds tab, build log and in-progress state.
- Problem: Step 4 says to open the **Builds** tab, which shows the build log with the new build in progress (claims 14, 15). Troubleshooting also refers to the Builds tab (claim 18).
- Evidence: No Builds tab or build log in this repo.
- Change: None until verified.
- Done when: A reviewer confirms the Builds tab name, that it shows a build log, and that a triggered build appears as in progress.

### builds-code-6
- Type: Verify claim
- Title: Verify that a triggered build starts from the repository.
- Problem: The intro and the feature goal say a new build starts from the Git repository when triggered (claim 1).
- Evidence: The manifest sends repo and branch (`sources/git-docker-create-source.ts:15-24`). No build trigger found in this repo.
- Change: None until verified.
- Done when: A reviewer triggers a build and confirms that it clones the linked repository and branch.

### builds-code-7
- Type: Verify claim
- Title: Verify the troubleshooting checks for branch contents and build context.
- Problem: "Check that the linked branch exists and contains your Dockerfile" and "Missing files in build context" describe build failures (claims 17, 20).
- Evidence: No Dockerfile existence check or build-context validation found in this repo.
- Change: None until verified.
- Done when: A reviewer confirms the failure messages a build shows for a missing Dockerfile and for files outside the context.

### builds-code-8
- Type: Verify claim
- Title: Verify the local docker build command.
- Problem: Troubleshooting "Docker build errors" says to run `docker build -f <dockerfile-path> <context-path>` (claim 19).
- Evidence: Not implemented or referenced in this repo.
- Change: None until verified. The command should work as written with a local Dockerfile and context.
- Done when: A reviewer runs the command on a sample project and it builds.

### builds-code-9
- Type: Verify claim
- Title: Verify the Logs and Container requirements links.
- Problem: "The build succeeds but the app fails at runtime" links to Logs and Container requirements (claim 22).
- Evidence: Neither page is in this repo.
- Change: None until verified. Fix the link text or target if either page is missing.
- Done when: Both links resolve to the intended pages.
