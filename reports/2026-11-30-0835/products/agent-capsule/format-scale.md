# Format report: Scale an AI Agent

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/agent-capsule/scale.md`
- **Doc type:** How-to guide (no `doc_type` frontmatter; decided in Step 1)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Scale an AI Agent. Goal: new resources saved in the Scale tab. Source: the doc's last step (no `## Goal` section) and `reports/2026-11-25-0828/products/agent-capsule/format-scale.md`.
- **Format check:** fail

## Content list (Check 1)

1. `goal`: Open the Agent Capsule and select **Scale** (step 1, under `## Scale your Agent capsule`).
2. `goal`: Click **Edit**; set **CPU**, **RAM**, **Storage**, **Replicas** (step 2).
3. `goal`: Click **Save** and confirm; resources show on **Scale** (step 3).
4. `prerequisite`: Account and a Space (cards). An existing Agent Capsule is needed but not listed.

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | fail | `doc_type` missing from frontmatter. |
| Check 1: Content | fail | Step 2 gives no values. |
| Check 2: Prerequisites | fail | The existing Agent Capsule prerequisite is missing. |
| Check 3: Links | pass | Both `href`s exist on disk. |
| Check 4: Format and style | fail | Step 3 says "On **Edit**" (not a screen); no values; the Troubleshooting fix is vague. |

## Tickets

### agent-scale-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### agent-scale-2
- **Type:** Format fix
- **Title:** State exact resource values and fix step 3 wording
- **Problem:** Step 2: "Set **CPU**, **RAM**, **Storage**, and **Replicas**." Step 3: "On **Edit**, click **Save**". Troubleshooting: "Check the message on the Scale tab."
- **Rule:** `how_to_format.md`, Steps: every value stated exactly; start with the screen's name.
- **Change:**
  - [ ] Step 2: state a value for each field.
  - [ ] Step 3: change "On **Edit**" to "On **Scale**".
  - [ ] Troubleshooting: give the cause and a concrete fix.
- **Done when:** Values are stated and the screen name is correct.

### agent-scale-3
- **Type:** Move to prerequisites
- **Title:** Add an existing Agent Capsule prerequisite card
- **Problem:** `## Prerequisites` lists only the account and a Space.
- **Rule:** FORMAT.MD Check 2.
- **Change:** Add a `🛠️ Agent Capsule` card linking to `/docs/shared/create-an-agent-capsule`.
- **Done when:** The card exists and its target exists.

### shared-create-an-agent-capsule
- **Type:** Shared page
- **Title:** Create a shared page for creating an Agent Capsule
- **Problem:** Already raised, not raised again. See `shared-create-an-agent-capsule` in `reports/2026-11-30-0835/products/agent-capsule/format-configure.md`.
- **Rule:** FORMAT.MD Check 2.
- **Change:** See that ticket.
- **Done when:** The page exists.

## Proposed outline

- Frontmatter (add `doc_type: how-to`), import, `# Scale Your AI Agent`, goal sentence.
- `## Prerequisites`: 👤 account, 📦 Space, 🛠️ Agent Capsule.
- `## Scale your Agent capsule`: 1. **Open the Scale tab**; 2. **Edit resources** (values); 3. **Save** (on **Scale**; resources show).
- `## Troubleshooting`: Save is disabled.
