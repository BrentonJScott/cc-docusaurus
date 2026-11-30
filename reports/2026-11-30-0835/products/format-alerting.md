# Format report: Set Up Deployment Notifications

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/alerting.md`
- **Doc type:** How-to guide (no `doc_type` frontmatter; decided in Step 1)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Set Up Deployment Notifications. Goal: receive a notification when a deployment completes. Source: the doc's intro (no `## Goal` section) and `reports/2026-11-25-0828/products/format-alerting.md`.
- **Format check:** fail

## Content list (Check 1)

1. `goal`: Open **Alerting** or **Notifications** in the dashboard menu (step 1, under `## Set up your deployment notifications`).
2. `goal`: Turn on in-app alerts, email alerts, or both for deployment completion (step 2).
3. `remove`: "You can also enable alerts for **Capsule Not Running**, **High CPU Usage**, and **High Memory Usage**." (step 2).
4. `goal`: Click **Save Preferences**; reload and confirm the toggles (step 3).
5. `goal`: Run or wait for a deployment and receive a notification (step 4).
6. `prerequisite`: Account (card). A deployable capsule is also needed for step 4 but not listed.

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | fail | `doc_type` missing from frontmatter. |
| Check 1: Content | fail | Step 2 contains `remove` content; steps 1, 2 and 4 offer alternatives. |
| Check 2: Prerequisites | pass | The account card links to an existing shared page. |
| Check 3: Links | pass | The `href` exists on disk. |
| Check 4: Format and style | fail | Steps give "or" options instead of one path. |

## Tickets

### alerting-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### alerting-2
- **Type:** Remove content
- **Title:** Remove the other alert types from step 2
- **Problem:** Step 2: "You can also enable alerts for **Capsule Not Running**, **High CPU Usage**, and **High Memory Usage**."
- **Rule:** FORMAT.MD Check 1: `remove` content (not needed for the goal).
- **Change:** Delete that sentence.
- **Done when:** Step 2 only covers deployment-completion alerts.

### alerting-3
- **Type:** Format fix
- **Title:** Give one path with exact values in steps 1, 2 and 4
- **Problem:** Step 1: "Open **Alerting** or **Notifications**". Step 2: "Turn on in-app alerts, email alerts, or both". Step 4: "Run a deployment, or wait for one to finish. You receive a notification in the channel you chose, in the app, by email, or both."
- **Rule:** `how_to_format.md`, Steps: state every value exactly, one path.
- **Change:**
  - [ ] Step 1: name the one menu item that exists.
  - [ ] Step 2: choose which toggles to turn on (for example, in-app and email for deployment completion).
  - [ ] Step 4: name one action (deploy a capsule) and state exactly what you see and where.
- **Done when:** Steps contain no "or" alternatives and each toggle is named.

## Proposed outline

- Frontmatter (add `doc_type: how-to`), import, `# Set Up Deployment Notifications`, goal sentence.
- `## Prerequisites`: 👤 account.
- `## Set up your deployment notifications`: 1. **Open notifications**; 2. **Enable deployment notifications** (named toggles); 3. **Save preferences**; 4. **Verify a deployment notification** (one action, one result).
- `## Troubleshooting`: Email alerts never arrive.
