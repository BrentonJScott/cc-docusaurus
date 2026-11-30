# Format report: Scale a Docker Container

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/docker-capsule/scale.md`
- **Doc type:** How-to guide (no `doc_type` frontmatter; decided in Step 1)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Scale a Docker Container. Goal: new resources saved in the Scale tab. Source: the doc's own last step (no `## Goal` section) and `reports/2026-11-25-0828/products/docker-capsule/format-scale.md`.
- **Format check:** fail

## Content list (Check 1)

1. `goal`: Open the Docker Capsule and select the **Scale** tab (step 1, under `## Scale your Docker Capsule`).
2. `goal`: Click **Edit**; adjust **CPU**, **RAM**, **Storage**, **Replicas**, **GPU** (step 2).
3. `goal`: Click **Save** and confirm; new resources show on **Scale** (step 3).
4. `prerequisite`: Account, Space, existing Docker Capsule (`## Prerequisites`, as cards).

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | fail | `doc_type` missing from frontmatter. |
| Check 1: Content | fail | Step 2 states no values to set, and "**GPU** (when shown)" is conditional. |
| Check 2: Prerequisites | fail | The Docker Capsule card links to a How-to guide, not a `docs/shared/` page. |
| Check 3: Links | pass | All three `href`s exist on disk. |
| Check 4: Format and style | fail | Step 2 has no values; the Troubleshooting fix is only "Check the message". |

## Tickets

### docker-scale-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### docker-scale-2
- **Type:** Format fix
- **Title:** State exact resource values and a concrete troubleshooting fix
- **Problem:** Step 2: "Adjust **CPU**, **RAM**, **Storage**, **Replicas**, and **GPU** (when shown)." Troubleshooting: "Some capsule types require the capsule to be on a paid plan or to be stopped before scaling storage. Check the message on the Scale tab."
- **Rule:** `how_to_format.md`, Steps: every value the goal depends on must be stated exactly. Troubleshooting: cause then fix.
- **Change:**
  - [ ] Step 2: state the value to set for each field (for example, **Replicas** to 2). Drop "(when shown)", or state the condition and the value.
  - [ ] Troubleshooting: name the Docker Capsule cause and the fix (which plan, or stop the capsule), not "Check the message".
- **Done when:** Step 2 lists exact values and the troubleshooting entry gives a cause and a fix.

### docker-scale-3
- **Type:** Move to prerequisites
- **Title:** Link a shared page for the existing Docker Capsule
- **Problem:** The `🛠️ Docker Capsule` card has `href: '/docs/products/docker-capsule/git/deploy'`.
- **Rule:** `how_to_format.md`, Prerequisites; FORMAT.MD Check 2.
- **Change:** Point the card to `/docs/shared/create-a-docker-capsule`.
- **Done when:** The card links to the shared page and it exists.

### shared-create-a-docker-capsule
- **Type:** Shared page
- **Title:** Create a shared page for creating a Docker Capsule
- **Problem:** Already raised, not raised again. See `shared-create-a-docker-capsule` in `reports/2026-11-30-0835/products/docker-capsule/format-configure.md`.
- **Rule:** FORMAT.MD Check 2.
- **Change:** See that ticket (`docs/shared/create-a-docker-capsule.md`).
- **Done when:** The page exists.

## Proposed outline

- Frontmatter (add `doc_type: how-to`), import, `# Scale Your Docker Container`, goal sentence.
- `## Prerequisites`: 👤 account, 📦 Space, 🛠️ Docker Capsule (`/docs/shared/create-a-docker-capsule`).
- `## Scale your Docker capsule`:
  1. **Open Scale**.
  2. **Edit resources**: **Edit**, then exact **CPU**, **RAM**, **Storage**, **Replicas**, **GPU** values.
  3. **Save**: confirm; new resources show on **Scale**.
- `## Troubleshooting`: Save is disabled (cause and fix).
