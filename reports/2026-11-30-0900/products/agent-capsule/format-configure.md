# Format report: Configure an AI Agent

- **Run:** 2026-11-30-0900
- **Doc file:** `docs/products/agent-capsule/configure.md`
- **Doc type:** How-to guide (`doc_type: how-to`, matches the page)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Configure an AI Agent. Goal (from description): updated capsule parameters and environment variables are saved.
- **Format check:** fail

## Content list (Check 1)

1. `prerequisite`: Account, Space, Agent Capsule (cards).
2. `goal`: Open the **Config** tab (step 1, under `## Configure your Agent Capsule`).
3. `goal`: Edit **Build**: set **Project Path** and **Run Command**, save (step 2). No values.
4. `goal`: Edit **Runtime**: set **Network Port** and **Health Check**, save (step 3). No values.
5. `goal`: Add or edit environment variables, save (step 4). No names or values.
6. `goal`: Edit **Agent Config**: provider, model, API settings (step 5). No values.
7. `goal`: Reload **Config**; saved values show (step 6).

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | pass | `doc_type: how-to` matches. |
| Check 1: Content | fail | Steps 2-5 state no values. |
| Check 2: Prerequisites | pass | All linked cards. |
| Check 3: Links | pass | All `href`s exist in `docs/shared/`. |
| Check 4: Format and style | fail | Steps 3 and 4 don't start with a screen name in bold; no values; step 5 is vague ("API-related settings"). |

## Tickets

### agent-configure-1
- **Type:** Format fix
- **Title:** State exact values and screen names in the configure steps
- **Problem:** Step 2: "Set **Project Path** and **Run Command**." Step 3: "Set **Network Port** and **Health Check**." Step 4: "Add or edit variables." Step 5: "change the public AI provider, model, or API-related settings."
- **Rule:** `how_to_format.md`, Steps: every value the goal depends on stated exactly; start the description with the screen's name in bold.
- **Change:**
  - [ ] Step 2: give exact Project Path and Run Command.
  - [ ] Step 3: start "On **Capsule Parameters**" and give exact Network Port and Health Check values.
  - [ ] Step 4: start with the screen name; give an exact variable name and value.
  - [ ] Step 5: name the exact provider, model and setting values.
- **Done when:** Every field the reader enters has a stated value.

## Proposed outline

- Frontmatter, import, `# Configure Your AI Agent`, goal sentence.
- `## Prerequisites`: 👤 account, 📦 Space, 🛠️ Agent Capsule.
- `## Configure your Agent Capsule`: 1. Open Config; 2. Edit build settings (values); 3. Edit runtime settings (values); 4. Set environment variables (values); 5. Update Agent Config (values); 6. Confirm saved settings.
- `## Troubleshooting`: Changes did not save.
