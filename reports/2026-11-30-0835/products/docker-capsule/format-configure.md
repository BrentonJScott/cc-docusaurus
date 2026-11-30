# Format report: Configure a Docker Container

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/docker-capsule/configure.md`
- **Doc type:** How-to guide (no `doc_type` frontmatter; decided in Step 1)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Configure a Docker Container. Goal: updated capsule parameters and environment variables saved. Source: the doc's own intro (it has no `## Goal` section) and `reports/2026-11-25-0828/products/docker-capsule/format-configure.md`.
- **Format check:** fail

## Content list (Check 1)

1. `goal`: Open the capsule and click the **Config** tab (step 1, under `## Configure your Docker container`).
2. `remove`: "In **Capsule Parameters**, you can edit **Build** and **Runtime** one at a time." (step 1, explanation of the UI).
3. `goal`: Edit **Build**: set **Docker File** and **Docker Build Context**, Save, confirm (step 2, labelled "Git only").
4. `goal`: Edit **Runtime**: **Network port**, **Health Check**, **Endpoint**, timeouts, Save, confirm (step 3).
5. `goal`: Set environment variables with **Key/Val Editor** or **Text Editor**, Save (step 4).
6. `goal`: Confirm **Capsule Parameters** and environment variables show the saved values (step 4).
7. `prerequisite`: Code Capsules account, a Space, an existing Docker Capsule (`## Prerequisites`, all as cards).

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | fail | `doc_type` missing from frontmatter. |
| Check 1: Content | fail | Step 1 explains the UI; step 2 is conditional ("Git only"); steps 3 and 4 offer options and a "such as" value. |
| Check 2: Prerequisites | fail | The Docker Capsule card links to a How-to guide (`/docs/products/docker-capsule/git/deploy`), not a page in `docs/shared/`. |
| Check 3: Links | pass | All three `href`s exist (`docs/shared/create-an-account.md`, `docs/shared/create-a-space.md`, `docs/products/docker-capsule/git/deploy.md`). The target of the third is the wrong kind of page (see Check 2). |
| Check 4: Format and style | fail | Double blank line before `## Configure your Docker container`; steps give options and "such as" values (see docker-configure-2). |

## Tickets

### docker-configure-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### docker-configure-2
- **Type:** Format fix
- **Title:** Give one path with exact values in the configure steps
- **Problem:** Step 1: "In **Capsule Parameters**, you can edit **Build** and **Runtime** one at a time." Step 2 is titled "Save the build parameters (Git only)". Step 3: "Set **Health Check** to **Automatic** or **Manual**, and enter the **Endpoint** ... such as `/health`." Step 4: "click **Key/Val Editor** or **Text Editor**." Two blank lines sit before `## Configure your Docker container`.
- **Rule:** `how_to_format.md`, Steps: state every value exactly, don't write "such as"; Check 1: `remove` content and unclear values.
- **Change:**
  - [ ] Step 1: delete the sentence about editing Build and Runtime one at a time.
  - [ ] Step 2: drop "(Git only)" from the title. This guide's prerequisite is a Git-deployed capsule, so write it for that path only.
  - [ ] Step 3: pick one **Health Check** mode and state it, then state the exact **Endpoint**, **Timeout (seconds)** and **Time to First Check (seconds)** values. Remove "such as `/health`".
  - [ ] Step 4: pick one editor (**Key/Val Editor**) and name the example variable and value.
  - [ ] Remove the extra blank line before `## Configure your Docker container`.
- **Done when:** No step contains "or" alternatives, "such as", or conditional labels, and each value the goal depends on is stated.

### docker-configure-3
- **Type:** Move to prerequisites
- **Title:** Link a shared page for the existing Docker Capsule
- **Problem:** `{type: 'link', href: '/docs/products/docker-capsule/git/deploy', label: '🛠️ Docker Capsule', ...}` links a How-to guide.
- **Rule:** `how_to_format.md`, Prerequisites: `href` is the shared page, `/docs/shared/<page>`. FORMAT.MD Check 2.
- **Change:** Change the card `href` to `/docs/shared/create-a-docker-capsule` once the shared page below exists.
- **Done when:** The card links to `/docs/shared/create-a-docker-capsule` and that page exists.

### shared-create-a-docker-capsule
- **Type:** Shared page
- **Title:** Create a shared page for creating a Docker Capsule
- **Problem:** Docs that need an existing Docker Capsule link to `docs/products/docker-capsule/git/deploy.md`, because no shared page exists. No `shared-create-a-docker-capsule` ticket exists in `reports/` (grep of all run folders). Also needed by `docs/products/docker-capsule/scale.md`.
- **Rule:** FORMAT.MD Check 2; `how_to_format.md`, Prerequisites.
- **Change:** Create `docs/shared/create-a-docker-capsule.md`, slug `/shared/create-a-docker-capsule`. Outline: open the capsule wizard in a Space; choose Docker Capsule, Team, Space; plan; Git source (repository, branch); Dockerfile location and build context; create the capsule; confirm the first build in the Builds section (taken from `deploy.md`).
- **Done when:** The page exists and the Docker Capsule cards link to it.

## Proposed outline

- Frontmatter (add `doc_type: how-to`), `DocCardList` import, `# Configure Your Docker Container`, one-sentence goal (same as description).
- `## Prerequisites`: cards for 👤 account, 📦 Space, 🛠️ Docker Capsule (`/docs/shared/create-a-docker-capsule`).
- `## Configure your Docker container`:
  1. **Open Config**: open the capsule, click **Config**.
  2. **Save the build parameters**: **Docker File**, **Docker Build Context**, Save, confirm.
  3. **Save the runtime parameters**: **Network port**, **Health Check** mode, **Endpoint**, timeouts, Save, confirm.
  4. **Save the environment variables**: **Key/Val Editor**, **Name**, **Value**, Save. End: the saved values show.
- `## Troubleshooting`: Changes did not save.
