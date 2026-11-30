# Format report: configure

- **Run:** 2026-11-30-0924
- **Doc file:** `docs/products/docker-capsule/configure.md`
- **Doc type:** How-to guide (from frontmatter `doc_type: how-to`, which matches the page)
- **Template used:** `formats/how_to_format.md`
- **Feature:** Configure a Docker container (taken from the doc's title; this docs site has no `DOCUMENTED_FEATURES.md` entry for it)
- **Goal:** Update the capsule parameters and environment variables of a Docker Capsule (GOAL: the saved values appear on the **Config** tab). Taken from the doc's `description`.
- **Format check: fail**

## Content list

| # | Instruction or statement | Label | Current heading |
|---|---|---|---|
| 1 | Update the capsule parameters and environment variables; saved values appear on the **Config** tab | goal (intro) | Title and description |
| 2 | Have a Code Capsules account | prerequisite | `## Prerequisites` |
| 3 | Have a Space | prerequisite | `## Prerequisites` |
| 4 | Have a Docker Capsule | prerequisite | `## Prerequisites` |
| 5 | Open the Docker Capsule in your Space and click the **Config** tab | goal | `## Configure your Docker container` |
| 6 | In **Capsule Parameters**, click **Edit** next to **Build** | goal | `## Configure your Docker container` |
| 7 | Set **Docker File** to the Dockerfile path (default `/Dockerfile`) | goal | `## Configure your Docker container` |
| 8 | Set **Docker Build Context** to the build context directory (default `/`) | goal | `## Configure your Docker container` |
| 9 | Click **Save**, then confirm; saving rebuilds and deploys the capsule | goal | `## Configure your Docker container` |
| 10 | In **Capsule Parameters**, click **Edit** next to **Runtime** | goal | `## Configure your Docker container` |
| 11 | Set **Network port** to the port the app listens on (default `3000`) | goal | `## Configure your Docker container` |
| 12 | Set **Health Check** and enter the **Endpoint** | goal | `## Configure your Docker container` |
| 13 | Click **Save**, then confirm; saving redeploys without a new build | goal | `## Configure your Docker container` |
| 14 | In the environment variables section, click **Key/Val Editor** | goal | `## Configure your Docker container` |
| 15 | Enter the variable **Name** and **Value**, then click **Save**; the capsule restarts | goal | `## Configure your Docker container` |
| 16 | **Capsule Parameters** and the environment variables now show the saved values | goal (end state) | `## Configure your Docker container` |
| 17 | Changes did not save: refresh the Capsule page, confirm you clicked **Save** on the correct section; some changes start a rebuild or redeploy | troubleshooting | `## Troubleshooting` |

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is present and the page walks through one task to one goal. |
| Check 1: Content (goal steps) | pass | Every `goal` instruction is inside the steps, no prerequisite or `remove` content is in the steps, and the last step ends with the saved values showing on **Config**. |
| Check 2: Prerequisites | pass | Account, Space, and Docker Capsule are each one card linking to an existing page in `docs/shared/`. |
| Check 3: Links | pass | `/docs/shared/create-an-account`, `/docs/shared/create-a-space`, and `/docs/shared/deploy-a-docker-capsule` all exist. No images. No live-site links. |
| Check 4: Format and style | fail | Steps 2, 3, and 4 have four or five sentences each instead of one to three short sentences or a short bulleted list; the frontmatter `title` doesn't match the `#` title; the troubleshooting body gives the fix before the cause. |

## Tickets

### configure-1

- **Type:** Format fix
- **Title:** Bring the Configure steps and troubleshooting in line with the How-to template.
- **Problem:**
  - Under `## Configure your Docker container`, step 2 **Save the build parameters** has four sentences ("In **Capsule Parameters**, click **Edit** next to **Build**. Set **Docker File** to ... (the default is `/Dockerfile`) and **Docker Build Context** to ... (the default is `/`). Click **Save**, then confirm. Saving rebuilds and deploys the capsule."), and the reader enters two values on one screen.
  - Step 3 **Save the runtime parameters** has five sentences and the reader enters three values (**Network port**, **Health Check**, **Endpoint**) on one screen.
  - Step 4 **Save the environment variables** has four sentences ("In the environment variables section of **Config**, click **Key/Val Editor**. Enter the variable **Name** and **Value**, then click **Save**. The capsule restarts with the new values. **Capsule Parameters** and the environment variables now show the values you saved.").
  - Frontmatter `title: "How to Configure a Docker Container"` doesn't match the page title `# Configure Your Docker Container`.
  - Under `## Troubleshooting`, the "Changes did not save" body gives the fix first ("Refresh the Capsule page and confirm you clicked **Save** ...") and the cause second ("Some changes start a rebuild or redeploy ...").
- **Rule:**
  - `how_to_format.md`, Steps: each step's description is "one to three short sentences, or a short bulleted list when the reader enters several values on one screen."
  - `how_to_format.md`, Template: the frontmatter `title` and the `#` title use the same `<Title>`.
  - `how_to_format.md`, Troubleshooting: "Body: one or two sentences, the cause and then the fix."
- **Change:**
  - [ ] Step 2: keep "In **Capsule Parameters**, click **Edit** next to **Build**." then a short bulleted list: **Docker File** with `/Dockerfile` as the default; **Docker Build Context** with `/` as the default. End with "Click **Save**, then confirm. The capsule rebuilds and deploys."
  - [ ] Step 3: keep "In **Capsule Parameters**, click **Edit** next to **Runtime**." then a short bulleted list: **Network port** (default `3000`); **Health Check** and its **Endpoint**. End with "Click **Save**, then confirm. The capsule redeploys without a new build."
  - [ ] Step 4: cut to three sentences or fewer, for example: "In the environment variables section, click **Key/Val Editor**. Enter the **Name** and **Value**, then click **Save**. The capsule restarts, and **Config** shows the values you saved."
  - [ ] Make the frontmatter `title` and the `#` title the same, for example both "Configure Your Docker Container".
  - [ ] Troubleshooting: rewrite the body as cause then fix, for example: "Saving starts a rebuild or redeploy that can take a few minutes, or **Save** was clicked in another section. Refresh the Capsule page and save the values again in the right section."
- **Done when:** every step description is at most three short sentences or a short bulleted list of values; the frontmatter `title` equals the `#` title; the troubleshooting body states the cause before the fix.

## Proposed outline

- **Title and description**
  - Frontmatter: `slug`, `title: "Configure Your Docker Container"`, `description`, `sidebar_label`, `doc_version: drift`, `doc_type: how-to`
  - `import DocCardList from '@theme/DocCardList';`
  - `# Configure Your Docker Container`
  - The description sentences, unchanged
- **## Prerequisites** (unchanged)
  - 👤 Code Capsules account → `/docs/shared/create-an-account`
  - 📦 A Space → `/docs/shared/create-a-space`
  - 🛠️ Docker Capsule → `/docs/shared/deploy-a-docker-capsule`
- **## Configure your Docker container**
  1. **Open Config**: open the Docker Capsule in your Space and click **Config**.
  2. **Save the build parameters**: **Edit** next to **Build**; bullets for **Docker File** and **Docker Build Context**; **Save**, confirm; the capsule rebuilds.
  3. **Save the runtime parameters**: **Edit** next to **Runtime**; bullets for **Network port** and **Health Check** / **Endpoint**; **Save**, confirm; the capsule redeploys.
  4. **Save the environment variables**: **Key/Val Editor**; **Name** and **Value**; **Save**; **Config** shows the saved values.
- **## Troubleshooting**
  - `<details>` "Changes did not save": cause (rebuild or redeploy in progress, or saved in another section), then fix (refresh and save in the right section).
