# Format report: Configure an AI Agent

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/agent-capsule/configure.md`
- **Doc type:** How-to guide (no `doc_type` frontmatter; decided in Step 1)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Configure an AI Agent. Goal: updated capsule parameters and environment variables saved. Source: the doc's intro (no `## Goal` section) and `reports/2026-11-25-0828/products/agent-capsule/format-configure.md`.
- **Format check:** fail

## Content list (Check 1)

1. `goal`: Edit **Build**: **Project Path**, **Run Command**, Save, confirm (step 1, under `## Configure your Agent Capsule`).
2. `goal`: Edit **Runtime**: **Network Port**, **Health Check** (step 2).
3. `goal`: Set environment variables and Save (step 3).
4. `goal`: Edit **Agent Config**: provider, model, API settings (step 4).
5. `goal`: Reload **Config**; saved values show (step 5).
6. `prerequisite`: Account and a Space (`## Prerequisites`, as cards). An existing Agent Capsule is needed but is not listed.

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | fail | `doc_type` missing from frontmatter. |
| Check 1: Content | fail | No step opens the capsule or **Config** tab; no values stated. |
| Check 2: Prerequisites | fail | The existing Agent Capsule prerequisite is missing from `## Prerequisites`. |
| Check 3: Links | pass | Both `href`s exist on disk. |
| Check 4: Format and style | fail | Intro sentence differs from the frontmatter `description`. |

## Tickets

### agent-configure-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### agent-configure-2
- **Type:** Missing goal step
- **Title:** Add a step that opens the capsule and the Config tab
- **Problem:** Step 1 starts "In **Capsule Parameters**, click **Edit** next to **Build**", with no step that opens the Agent Capsule or the **Config** tab.
- **Rule:** `how_to_format.md`, Steps: steps must reach the goal from a logged-in reader.
- **Change:** Add a first step: open the Agent Capsule in your Space and click the **Config** tab.
- **Done when:** The first step opens **Config**.

### agent-configure-3
- **Type:** Format fix
- **Title:** State exact values and match the intro to the description
- **Problem:** Step 1: "Set **Project Path** and **Run Command**." Step 2: "Set **Network Port** and **Health Check**." Step 4: "change the public AI provider, model, or API-related settings." The intro "Change agent build settings, runtime, environment variables, and provider configuration on the **Config** tab..." differs from the frontmatter `description`.
- **Rule:** `how_to_format.md`, Steps: state every value exactly. Title and description: the sentence under the title repeats the `description`.
- **Change:**
  - [ ] Steps 1 and 2: state the value for each field (project path, run command, port, health check mode).
  - [ ] Step 3: name an example variable and value.
  - [ ] Step 4: name the provider, model and setting to change, with its value.
  - [ ] Make the intro identical to the frontmatter `description`.
- **Done when:** No step says "set X" without a value, and the intro matches the description.

### agent-configure-4
- **Type:** Move to prerequisites
- **Title:** Add an existing Agent Capsule prerequisite card
- **Problem:** `## Prerequisites` lists only the account and a Space.
- **Rule:** FORMAT.MD Check 2: every prerequisite must be a linked card.
- **Change:** Add `{type: 'link', href: '/docs/shared/create-an-agent-capsule', label: '🛠️ Agent Capsule', description: 'Create the Capsule first.'}`.
- **Done when:** The card exists and its target exists.

### shared-create-an-agent-capsule
- **Type:** Shared page
- **Title:** Create a shared page for creating an Agent Capsule
- **Problem:** No `docs/shared/create-an-agent-capsule.md` and no Agent Capsule deploy guide in `docs/products/agent-capsule/`. No existing ticket in `reports/` (grep of all run folders). Also needed by `docs/products/agent-capsule/scale.md`.
- **Rule:** FORMAT.MD Check 2.
- **Change:** Create `docs/shared/create-an-agent-capsule.md`, slug `/shared/create-an-agent-capsule`. Outline: open the capsule wizard in a Space; choose Agent Capsule, Team, Space; plan; source; build settings; agent config; create the capsule; confirm the first build.
- **Done when:** The page exists and the Agent Capsule cards link to it.

## Proposed outline

- Frontmatter (add `doc_type: how-to`), import, `# Configure Your AI Agent`, sentence identical to `description`.
- `## Prerequisites`: 👤 account, 📦 Space, 🛠️ Agent Capsule.
- `## Configure your Agent Capsule`:
  1. **Open Config**.
  2. **Edit build settings** (values).
  3. **Edit runtime settings** (values).
  4. **Set environment variables** (example).
  5. **Update Agent Config** (values).
  6. **Confirm the saved settings**: reload; values show.
- `## Troubleshooting`: Changes did not save.
