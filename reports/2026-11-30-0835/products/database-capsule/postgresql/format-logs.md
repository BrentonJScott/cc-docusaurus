# Format report: logs

- **Run:** 2026-11-30-0835
- **Doc:** `docs/products/database-capsule/postgresql/logs.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature:** View logs for a PostgreSQL Database Capsule
- **Goal:** Expect to see capsule, build, and access log streams on the **Logs** tab
- **Goal source:** the doc's own text (no `## Goal` section; the doc's `description`) plus `reports/2026-11-25-0828/products/database-capsule/postgresql/format-logs.md`
- **Format check:** fail

## Content list

| # | Label | Heading | Instruction or statement |
|---|---|---|---|
| 1 | goal-statement | title | One-line goal: Capsule, Build and Access logs shown on **Logs** |
| 2 | prerequisite | ## Prerequisites | Code Capsules account, linked to `/docs/shared/create-an-account` (exists) |
| 3 | prerequisite | ## Prerequisites | A Space, linked to `/docs/shared/create-a-space` (exists) |
| 4 | prerequisite (missing) | (none) | An existing PostgreSQL Capsule is needed but is not listed |
| 5 | goal | ## View your PostgreSQL logs | 1. Open the Capsule |
| 6 | goal | ## View your PostgreSQL logs | 2. Open **Logs** |
| 7 | goal | ## View your PostgreSQL logs | 3. Open **Capsule logs**, **Build logs** or **Access logs**; latest entries appear |
| 8 | goal (troubleshooting) | ## Troubleshooting | Build logs are empty |

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | pass | All steps are needed for the goal, no prerequisite or remove content is in the steps, and the last step states what the reader sees. |
| Check 2: Prerequisites | fail | The steps start from "open the PostgreSQL Capsule" but no PostgreSQL Capsule card is in `## Prerequisites`. See `shared-create-a-postgresql-capsule` (defined in `reports/2026-11-30-0835/products/database-capsule/postgresql/format-backups.md`). |
| Check 3: Links | pass | Both shared links exist in `docs/shared/`. |
| Check 4: Format and style | pass | Sections, headings, bold step titles, and `<details>` troubleshooting match the template. Only the missing `doc_type` remains. |

## Tickets

### logs-1

- **ID:** logs-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** The frontmatter of `docs/products/database-capsule/postgresql/logs.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### logs-2

- **ID:** logs-2
- **Type:** Move to prerequisites
- **Title:** Add a PostgreSQL Capsule prerequisite card
- **Problem:** `## Prerequisites` lists an account and a Space, but step 1 says to open the PostgreSQL Capsule.
- **Rule:** `how_to_format.md`, Prerequisites; `FORMAT.MD`, Check 2.
- **Change:** Add `{type: 'link', href: '/docs/shared/create-a-postgresql-capsule', label: '🛠️ PostgreSQL Capsule', description: 'Create the Capsule first.'}`. Depends on `shared-create-a-postgresql-capsule`.
- **Done when:** The card exists and resolves.

## Proposed outline

```md
---
slug: "/products/database-capsule/postgresql/logs"
title: "How to View a PostgreSQL Database"
description: >-
  <unchanged>
doc_type: how-to
doc_version: drift
---

import DocCardList from '@theme/DocCardList';

# <Verb> Your <Thing>

<Same sentences as description.>

## Prerequisites

<DocCardList: 👤 account, 📦 Space, 🛠️ PostgreSQL Capsule (/docs/shared/create-a-postgresql-capsule)>

## <Verb> your <thing>

1. **Open the Capsule**: In your Space, open the PostgreSQL Capsule.
2. **Open Logs**: Click the **Logs** tab.
3. **Choose a log stream**: On **Logs**, open **Capsule logs**, **Build logs**, or **Access logs**. The latest entries appear.

## Troubleshooting

<details> existing entry kept </details>
```