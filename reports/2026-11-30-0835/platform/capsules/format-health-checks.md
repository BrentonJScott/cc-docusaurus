# Format report: health-checks.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/platform/capsules/health-checks.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature / goal source:** the doc's own intro (no `## Goal` section) plus `reports/2026-11-25-0828/platform/capsules/format-health-checks.md` (Feature: Configure Health Checks; Goal: Expect to see the health check settings saved on the capsule).
- **Format check:** fail

## Content list

1. prerequisite: Code Capsules account card, `## Prerequisites`
2. prerequisite: "A Docker Capsule" card linking to the Docker Capsule deploy how-to, `## Prerequisites`
3. goal (unclear): Open the Capsule, select **Configure** "(or **Config**, depending on Capsule type)", `## Configure your health check` step 1
4. goal: Set **Health Check** to **Automatic**, **Endpoint** `/health`, step 2
5. goal (unclear): "Save or redeploy if prompted", step 3
6. goal: Reopen Configure; **Health Check** shows **Automatic** and **Endpoint** `/health`, step 4
7. troubleshooting entry (1), `## Troubleshooting`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content | fail | Steps 1 and 3 are ambiguous ("or **Config**, depending on Capsule type", "Save or redeploy if prompted"); the exact tab and button are not named. |
| Check 2: Prerequisites | fail | "A Docker Capsule" card links to a how-to, not a shared page, and no shared page for a deployed capsule exists. |
| Check 3: Links | pass | Docker deploy, docker configure and create-an-account all exist; no images. |
| Check 4: Format and style | fail | Step 3 contains explanation beyond the action ("Changing the health check redeploys the Capsule without a new build."). |

## Tickets

### health-checks-1

- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### health-checks-2

- **Type:** Format fix
- **Title:** Name the exact tab and save action in steps 1 and 3.
- **Problem:** Step 1 says "select the **Configure** tab (or **Config**, depending on Capsule type)". Step 3 says "Save or redeploy if prompted. Changing the health check redeploys the Capsule without a new build."
- **Rule:** `how_to_format.md`, Steps: every value stated exactly; one to three short sentences; steps contain only actions.
- **Change:**
  - [ ] Step 1: name one Capsule type (Docker Capsule) and its exact tab name.
  - [ ] Step 3: name the exact button (for example **Save**) and drop the redeploy explanation, or move it into one short sentence stating what the reader sees.
  - [ ] Step 4: keep as the goal check (settings shown after reopening).
- **Done when:** Steps 1 and 3 name one tab and one button with no "or" alternatives.

### health-checks-3

- **Type:** Move to prerequisites
- **Title:** Link the Docker Capsule prerequisite to a shared page.
- **Problem:** Card `🛠️ A Docker Capsule` has `href` `/docs/products/docker-capsule/git/deploy`, a how-to page.
- **Rule:** `how_to_format.md`, Prerequisites: `href` is a shared page `/docs/shared/<page>`; `FORMAT.MD`, Check 2.
- **Change:** Point the card at `/docs/shared/deploy-a-docker-capsule` once shared-deploy-a-docker-capsule exists.
- **Done when:** All prerequisite cards link to pages under `docs/shared/`.

### shared-deploy-a-docker-capsule

- **Type:** Shared page
- **Title:** Create a shared page for deploying a Docker Capsule.
- **Problem:** No shared page covers having a running Capsule. No existing `shared-*` ticket in `reports/` covers it (checked all run folders).
- **Rule:** `FORMAT.MD`, Check 2.
- **Change:** Create `docs/shared/deploy-a-docker-capsule.md`, slug `/shared/deploy-a-docker-capsule`. Outline: what the reader needs (account, Space, repo), a short pointer to `/docs/products/docker-capsule/git/deploy`, and how to confirm the Capsule is running.
- **Done when:** The file exists and the prerequisite card in this guide links to it.

## Proposed outline

```md
# Configure Health Checks

<Repeat description.>

## Prerequisites
<DocCardList: 👤 account, 🛠️ A running Docker Capsule (docs/shared/deploy-a-docker-capsule)>

## Configure your health check
1. **Open Configure** - Open the Docker Capsule, select the exact tab
2. **Set Automatic health check** - Health Check Automatic, Endpoint /health
3. **Save the settings** - exact button
4. **Confirm the saved settings** - Health Check shows Automatic, Endpoint shows /health

## Troubleshooting
<details> Replicas never become healthy </details>
```
