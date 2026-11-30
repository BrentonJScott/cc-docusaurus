# Format report: logs

- **Run:** 2026-11-30-0924
- **Doc file:** `docs/products/database-capsule/postgresql/logs.md`
- **Doc type:** How-to guide (frontmatter `doc_type: how-to`, matches the page)
- **Template used:** `formats/how_to_format.md` (with `formats/writing_style.md`)
- **Feature:** How to View Logs for a PostgreSQL Database (from the doc's title; this docs site has no `DOCUMENTED_FEATURES.md` entry, so that setup step was skipped)
- **Goal:** View Capsule logs, Build logs, and Access logs for your PostgreSQL Capsule on Code Capsules. (from the doc's `description`)
- **Format check: fail**

## Content list

| # | Instruction or statement | Heading | Label |
|---|---|---|---|
| 1 | "View **Capsule logs**, **Build logs**, and **Access logs** for your PostgreSQL Capsule on Code Capsules." | `# View Your PostgreSQL Logs` | description (repeats the goal) |
| 2 | Card: "👤 Code Capsules account" – "Sign up and open your Personal Team." → `/docs/shared/create-an-account` | `## Prerequisites` | prerequisite |
| 3 | Card: "📦 A Space" – "Create a Space to deploy into." → `/docs/shared/create-a-space` | `## Prerequisites` | prerequisite |
| 4 | Card: "🛠️ PostgreSQL Capsule" – "Create the Capsule first." → `/docs/shared/create-a-postgresql-capsule` | `## Prerequisites` | prerequisite |
| 5 | **Open the Capsule**: "In your Space, select the PostgreSQL Capsule." | `## View your PostgreSQL logs` | goal |
| 6 | **Open Logs**: "On the Capsule, click the **Logs** tab." | `## View your PostgreSQL logs` | goal |
| 7 | **Choose a log stream**: "On **Logs**, open **Capsule logs**, **Build logs**, or **Access logs**. The latest entries for the stream you selected appear on **Logs**." | `## View your PostgreSQL logs` | goal (ends with the reader seeing the goal) |
| 8 | Troubleshooting entry "Build logs are empty": "Trigger a new build from the **Deploy** tab or push to the connected branch, then refresh **Build logs**." | `## Troubleshooting` | troubleshooting fix (required section under `how_to_format.md`; not a step) |

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is set and the page walks through one task to one goal. |
| Check 1: Content (goal steps) | pass | All `goal` items are in the steps section; no `prerequisite` or `remove` items are in it. The last step ends with the reader seeing the latest log entries, which matches the goal. |
| Check 2: Prerequisites | pass | Account, Space, and PostgreSQL Capsule are each one card linking to an existing shared page in `docs/shared/`. Nothing is explained on the page. |
| Check 3: Links | pass | `/docs/shared/create-an-account`, `/docs/shared/create-a-space`, and `/docs/shared/create-a-postgresql-capsule` all exist (slugs `/shared/...` in `docs/shared/`). No images. No links to the live product site. |
| Check 4: Format and style | fail | Sections and order match the template, but the Troubleshooting body gives only a fix, with no cause. |

## Tickets

### logs-1
- **ID:** logs-1
- **Type:** Format fix
- **Title:** Give the Troubleshooting entry its cause before the fix.
- **Problem:** Under `## Troubleshooting`, the entry `<summary>Build logs are empty</summary>` has the body "Trigger a new build from the **Deploy** tab or push to the connected branch, then refresh **Build logs**." It states only a fix; it doesn't say why Build logs are empty.
- **Rule:** `how_to_format.md`, Troubleshooting: "Each entry **must** be one `<details>` block: … Body: one or two sentences, the cause and then the fix."
- **Change:**
  - [ ] Rewrite the body of the "Build logs are empty" entry as one or two sentences: first the cause (for example, that no build has run on this Capsule yet), then the fix.
- **Done when:** The body of every `<details>` entry under `## Troubleshooting` states a cause in its first sentence (or clause) and the fix after it, in no more than two sentences.

## Proposed outline

- Frontmatter: `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, `doc_type: how-to` (unchanged)
- `import DocCardList from '@theme/DocCardList';`
- `# View Your PostgreSQL Logs`
  - One sentence repeating the description: view Capsule logs, Build logs, and Access logs for your PostgreSQL Capsule.
- `## Prerequisites`
  - `DocCardList`: 👤 Code Capsules account (`/docs/shared/create-an-account`), 📦 A Space (`/docs/shared/create-a-space`), 🛠️ PostgreSQL Capsule (`/docs/shared/create-a-postgresql-capsule`)
- `## View your PostgreSQL logs`
  1. **Open the Capsule**
  2. **Open Logs**
  3. **Choose a log stream** (ends with the latest entries appearing on **Logs**)
- `## Troubleshooting`
  - `<details>` "Build logs are empty": cause, then fix (trigger a build, then refresh **Build logs**)
