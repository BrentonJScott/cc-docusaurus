# Format report: Scale a WordPress Site

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/wordpress-capsule/scale.md`
- **Doc type:** How-to guide (no `doc_type` frontmatter; decided in Step 1)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Scale a WordPress Site. Goal: new resources saved in the Scale tab. Source: the doc's last step (no `## Goal` section) and `reports/2026-11-25-0828/products/wordpress-capsule/format-scale.md`.
- **Format check:** fail

## Content list (Check 1)

1. `goal`: Open the WordPress Capsule and select **Scale** (step 1, under `## Scale your WordPress site`).
2. `goal`: Click **Edit**; adjust **CPU**, **RAM**, **Storage**, **Replicas** (step 2).
3. `goal`: Click **Save** and confirm; resources show on **Scale** (step 3).
4. `prerequisite`: Account and a Space (cards). An existing WordPress Capsule is needed but not listed.

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | fail | `doc_type` missing from frontmatter. |
| Check 1: Content | fail | Step 2 gives no values. |
| Check 2: Prerequisites | fail | The existing WordPress Capsule prerequisite is missing. |
| Check 3: Links | pass | Both `href`s exist on disk. |
| Check 4: Format and style | fail | No values in step 2; the Troubleshooting fix is vague. |

## Tickets

### wordpress-scale-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### wordpress-scale-2
- **Type:** Format fix
- **Title:** State exact resource values and a concrete troubleshooting fix
- **Problem:** Step 2: "Adjust **CPU**, **RAM**, **Storage**, and **Replicas**." Troubleshooting: "Check the message on the Scale tab."
- **Rule:** `how_to_format.md`, Steps: every value stated exactly; Troubleshooting: cause then fix.
- **Change:**
  - [ ] Step 2: state a value for each field.
  - [ ] Troubleshooting: give a WordPress-specific cause and fix.
- **Done when:** Values are stated and the entry gives a cause and a fix.

### wordpress-scale-3
- **Type:** Move to prerequisites
- **Title:** Add an existing WordPress Capsule prerequisite card
- **Problem:** `## Prerequisites` lists only the account and a Space.
- **Rule:** FORMAT.MD Check 2.
- **Change:** Add a `🛠️ WordPress Capsule` card linking to `/docs/shared/create-a-wordpress-capsule`.
- **Done when:** The card exists and its target exists.

### shared-create-a-wordpress-capsule
- **Type:** Shared page
- **Title:** Create a shared page for creating a WordPress Capsule
- **Problem:** No `docs/shared/create-a-wordpress-capsule.md`, and no WordPress deploy guide in `docs/products/wordpress-capsule/`. No existing ticket in `reports/` (grep of all run folders).
- **Rule:** FORMAT.MD Check 2.
- **Change:** Create `docs/shared/create-a-wordpress-capsule.md`, slug `/shared/create-a-wordpress-capsule`. Outline: open the capsule wizard in a Space; choose WordPress Capsule, Team, Space; plan; create the capsule; confirm the site is running.
- **Done when:** The page exists and the card links to it.

## Proposed outline

- Frontmatter (add `doc_type: how-to`), import, `# Scale Your WordPress Site`, goal sentence.
- `## Prerequisites`: 👤 account, 📦 Space, 🛠️ WordPress Capsule.
- `## Scale your WordPress site`: 1. **Open Scale**; 2. **Edit resources** (values); 3. **Save** (resources show on **Scale**).
- `## Troubleshooting`: Save is disabled.
