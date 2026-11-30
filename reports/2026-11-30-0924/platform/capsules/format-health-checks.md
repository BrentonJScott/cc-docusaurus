# Format report: health-checks

- Run: 2026-11-30-0924
- Doc: docs/platform/capsules/health-checks.md
- Doc type: How-to guide (from frontmatter `doc_type: how-to`, which matches the page)
- Template: `formats/how_to_format.md`
- Feature: Configure Health Checks (taken from the doc's title; this docs site has no DOCUMENTED_FEATURES entry for its docs)
- Goal: Turn on an HTTP health check for a Capsule. When you finish, the health check settings are saved on the Capsule. (taken from the doc's `description`)
- Format check: fail

## Content list

| # | Instruction or statement | Label | Current heading |
|---|---|---|---|
| 1 | Have a Code Capsules account ("Sign up and open your Personal Team.") | prerequisite | `## Prerequisites` |
| 2 | Have a Docker Capsule ("Deploy a Docker Capsule first.") | prerequisite | `## Prerequisites` |
| 3 | "Open the Docker Capsule and click the **Config** tab." | goal | `## Configure your health check` (step 1) |
| 4 | "In **Capsule Parameters**, click **Edit** next to **Runtime**." | goal | `## Configure your health check` (step 2) |
| 5 | "Set **Health Check** to **Automatic** and **Endpoint** to `/health`." | goal | `## Configure your health check` (step 2) |
| 6 | "Your application must respond with HTTP status `200`–`399` on that path." | remove | `## Configure your health check` (step 2) |
| 7 | "Click **Save**, then confirm. The capsule redeploys without a new build." | goal | `## Configure your health check` (step 3) |
| 8 | "In **Capsule Parameters**, **Runtime** shows **Health Check** as **Automatic** and **Endpoint** as `/health`." | goal | `## Configure your health check` (step 4) |
| 9 | Troubleshooting: "Replicas never become healthy": add a `GET /health` route that returns `200` quickly, don't protect `/health` with login, see Configure a Docker Capsule for Manual timeout settings | troubleshooting | `## Troubleshooting` |

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is present and the page walks through one task to one goal. |
| Check 1: Content (goal steps) | fail | Item 6 is an explanation of how the health check judges the app, not an action needed to save the settings, and it sits inside the steps. All goal actions are in the steps, and the last step shows the saved settings, which matches the goal. |
| Check 2: Prerequisites | pass | Both prerequisites are cards linking to existing shared pages (`/docs/shared/create-an-account`, `/docs/shared/deploy-a-docker-capsule`), and neither is explained on the page. |
| Check 3: Links | pass | `/docs/shared/create-an-account`, `/docs/shared/deploy-a-docker-capsule`, and `/docs/products/docker-capsule/configure` all exist in `docs/` by slug. No images. No live product site links. |
| Check 4: Format and style | fail | Sections, order, import, title, description, cards, and step list match the template. The troubleshooting entry's body is three sentences and gives no cause before the fix. |

## Tickets

### health-checks-1
- **Type:** Remove content
- **Title:** Remove the application response explanation from step 2.
- **Problem:** Under `## Configure your health check`, step 2 **Set the health check** ends with "Your application must respond with HTTP status `200`–`399` on that path." This explains how the health check evaluates the app. It isn't an action, and it isn't needed to save the health check settings, which is the goal.
- **Rule:** `FORMAT.MD`, Check 1 (How-to guide): no `remove` instruction may be inside the steps. `how_to_format.md`, Steps: "Steps contain only the actions needed to reach the goal."
- **Change:** Delete the sentence "Your application must respond with HTTP status `200`–`399` on that path." from step 2. The troubleshooting entry already tells the reader what the `/health` route must return.
- **Done when:** Step 2 contains only the **Edit** and **Health Check**/**Endpoint** actions, and no sentence in `## Configure your health check` explains how the health check judges the app.

### health-checks-2
- **Type:** Format fix
- **Title:** Rewrite the troubleshooting entry as cause then fix in one or two sentences.
- **Problem:** Under `## Troubleshooting`, the entry "Replicas never become healthy" has a three-sentence body: "Add a `GET /health` route that returns `200` quickly. Do not protect `/health` with application login. See [Configure a Docker Capsule](/docs/products/docker-capsule/configure) for Manual timeout settings if startup takes longer than 10 seconds." It starts with the fix and never states the cause.
- **Rule:** `how_to_format.md`, Troubleshooting: "Body: one or two sentences, the cause and then the fix."
- **Change:**
  - [ ] Rewrite the body as one or two sentences that first name the cause (the app doesn't return a `200`–`399` status on `/health` in time, for example because the route is missing, behind login, or startup is slow) and then the fix (add an unprotected `GET /health` route that returns `200` quickly).
  - [ ] If the slow-startup case still needs the link to [Configure a Docker Capsule](/docs/products/docker-capsule/configure), make it a separate `<details>` entry with its own symptom, cause, and fix in one or two sentences.
- **Done when:** Every `<details>` body under `## Troubleshooting` is one or two sentences that state the cause and then the fix.

## Proposed outline

- Frontmatter: `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, `doc_type: how-to` (unchanged)
- `import DocCardList from '@theme/DocCardList';`
- `# Configure Health Checks`
  - "Turn on an HTTP health check for a Capsule. When you finish, the health check settings are saved on the Capsule."
- `## Prerequisites`
  - Card: 👤 Code Capsules account → `/docs/shared/create-an-account`
  - Card: 🛠️ A Docker Capsule → `/docs/shared/deploy-a-docker-capsule`
- `## Configure your health check`
  1. **Open Config**: open the Docker Capsule and click the **Config** tab.
  2. **Set the health check**: in **Capsule Parameters**, click **Edit** next to **Runtime**; set **Health Check** to **Automatic** and **Endpoint** to `/health`.
  3. **Save the settings**: click **Save**, then confirm; the Capsule redeploys without a new build.
  4. **Confirm the saved settings**: **Runtime** shows **Health Check** as **Automatic** and **Endpoint** as `/health`.
- `## Troubleshooting`
  - `<details>` Replicas never become healthy: cause (the app doesn't return `200`–`399` on `/health`, for example the route is missing or behind login), then fix (add an unprotected `GET /health` route that returns `200` quickly).
  - `<details>` (optional) Replicas fail health checks during slow startup: cause (startup takes longer than 10 seconds), then fix (set Manual timeout settings, linking [Configure a Docker Capsule](/docs/products/docker-capsule/configure)).
