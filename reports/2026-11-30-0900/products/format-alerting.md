# Format report: Set Up Deployment Notifications

- **Run:** 2026-11-30-0900
- **Doc file:** `docs/products/alerting.md`
- **Doc type:** How-to guide (`doc_type: how-to`, matches the page)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Deployment notifications. Goal (from description): you receive a notification when a deployment completes.
- **Format check:** fail

## Content list (Check 1)

1. `prerequisite`: Code Capsules account (card).
2. `goal`: Open **Notifications** (step 1, under `## Set up your deployment notifications`).
3. `goal`: Turn on in-app and email alerts for deployment completion (step 2).
4. `goal`: Click **Save Preferences**; reload and confirm (step 3).
5. `prerequisite`: "Deploy a capsule" (step 4). Needs an existing Space and capsule; neither is a listed prerequisite.
6. `goal`: Receive the notification in the app and by email (step 4).

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | pass | `doc_type: how-to` matches. |
| Check 1: Content | fail | Step 4 instructs the reader to deploy a capsule, which is a prerequisite, not part of enabling alerts. |
| Check 2: Prerequisites | fail | A Space and an existing capsule are needed to verify the goal but aren't listed. |
| Check 3: Links | pass | `/docs/shared/create-an-account` exists. |
| Check 4: Format and style | pass | Headings and steps follow the template. |

## Tickets

### alerting-1
- **Type:** Move to prerequisites
- **Title:** Move "deploy a capsule" to Prerequisites
- **Problem:** Step 4 "Verify a deployment notification": "Deploy a capsule. When the deployment completes, you receive a notification..." Only the account is listed under `## Prerequisites`.
- **Rule:** `how_to_format.md`, Prerequisites and Steps; FORMAT.MD Check 2.
- **Change:**
  - [ ] Add cards `📦 A Space` (`/docs/shared/create-a-space`) and a deployed-capsule card linking to an existing shared page in `docs/shared/`.
  - [ ] Reword step 4 so it ends with the reader receiving the notification for their next deployment, without telling them how to deploy.
- **Done when:** Prerequisites list every item the final step relies on and each link resolves.

## Proposed outline

- Frontmatter, import, `# Set Up Deployment Notifications`, goal sentence.
- `## Prerequisites`: 👤 account, 📦 Space, 🛠️ a deployed capsule.
- `## Set up your deployment notifications`: 1. Open notifications; 2. Enable deployment notifications; 3. Save preferences; 4. Receive a deployment notification.
- `## Troubleshooting`: email alerts never arrive.
