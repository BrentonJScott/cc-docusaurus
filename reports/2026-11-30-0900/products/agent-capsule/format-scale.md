# Format report: Scale an AI Agent

- **Run:** 2026-11-30-0900
- **Doc file:** `docs/products/agent-capsule/scale.md`
- **Doc type:** How-to guide (`doc_type: how-to` in frontmatter, matches the page)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Scale an AI Agent. Goal (from the doc description/intro): allocate more CPU and memory to the Agent Capsule; new resources saved on Scale.
- **Format check:** fail

## Content list (Check 1)

1. `prerequisite`: Account, Space, existing capsule (cards under `## Prerequisites`).
2. `goal`: Open the capsule and select **Scale** (step 1, under `## Scale your Agent capsule`).
3. `goal`: Click **Edit** and adjust resource fields (step 2). No values stated.
4. `goal`: Click **Save**, confirm; resources show on **Scale** (step 3).

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | pass | `doc_type: how-to` matches. |
| Check 1: Content | fail | Step 2 states no value for any field; the goal depends on them. |
| Check 2: Prerequisites | pass | Every prerequisite is a linked card. |
| Check 3: Links | pass | All `href`s exist in `docs/shared/`. |
| Check 4: Format and style | fail | Step 2 says "Adjust" with no values; Troubleshooting fix is vague. |

## Tickets

### agent-scale-1
- **Type:** Format fix
- **Title:** State exact resource values and make the troubleshooting fix concrete
- **Problem:** Step 2: "Set **CPU**, **RAM**, **Storage**, and **Replicas**.". Troubleshooting: "Read the message on the **Scale** tab, which names the requirement that blocks saving."
- **Rule:** `how_to_format.md`, Steps: every value the goal depends on must be stated exactly (no "your plan"); Troubleshooting: cause then fix.
- **Change:**
  - [ ] Step 2: state a value for each field (CPU, RAM, Storage, Replicas).
  - [ ] Troubleshooting: name the exact requirement and the action that clears it.
- **Done when:** Every field in step 2 has a stated value and the troubleshooting entry names a concrete fix.

## Proposed outline

- Frontmatter, import, `# Scale Your ...`, goal sentence.
- `## Prerequisites`: 👤 account, 📦 Space, 🛠️ capsule.
- `## Scale your Agent capsule`: 1. **Open Scale**; 2. **Edit resources** (exact values); 3. **Save** (on **Scale**; resources show).
- `## Troubleshooting`: Save is disabled (cause and fix).
