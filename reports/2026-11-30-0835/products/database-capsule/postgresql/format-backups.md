# Format report: backups

- **Run:** 2026-11-30-0835
- **Doc:** `docs/products/database-capsule/postgresql/backups.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature:** Back Up a PostgreSQL Database
- **Goal:** Expect to see a backup created and available to restore
- **Goal source:** the doc's own text (no `## Goal` section; the doc's `description`) plus `reports/2026-11-25-0828/products/database-capsule/postgresql/format-backups.md`
- **Format check:** fail

## Content list

| # | Label | Heading | Instruction or statement |
|---|---|---|---|
| 1 | goal-statement | title | One-line goal: completed backup listed and available to restore |
| 2 | prerequisite | ## Prerequisites | Code Capsules account, linked to `/docs/shared/create-an-account` (exists) |
| 3 | prerequisite | ## Prerequisites | A Space, linked to `/docs/shared/create-a-space` (exists) |
| 4 | prerequisite (missing) | (none) | An existing PostgreSQL Capsule is needed but is not listed |
| 5 | goal | ## Back up your PostgreSQL database | 1. Open the Capsule |
| 6 | goal | ## Back up your PostgreSQL database | 2. Open **Backups** |
| 7 | goal | ## Back up your PostgreSQL database | 3. **Create backup**; wait for **Completed** |
| 8 | goal | ## Back up your PostgreSQL database | 4. Backup listed with timestamp and available to restore |
| 9 | goal (troubleshooting) | ## Troubleshooting | Backup stays in progress |

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | pass | All steps are needed for the goal, no prerequisite or remove content is in the steps, and the last step states what the reader sees. |
| Check 2: Prerequisites | fail | The steps start from "open the PostgreSQL Capsule" but no PostgreSQL Capsule card is in `## Prerequisites`. See `shared-create-a-postgresql-capsule` (defined in this report). |
| Check 3: Links | pass | Both shared links exist in `docs/shared/`. |
| Check 4: Format and style | pass | Sections, headings, bold step titles, and `<details>` troubleshooting match the template. Only the missing `doc_type` remains. |

## Tickets

### backups-1

- **ID:** backups-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** The frontmatter of `docs/products/database-capsule/postgresql/backups.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### backups-2

- **ID:** backups-2
- **Type:** Move to prerequisites
- **Title:** Add a PostgreSQL Capsule prerequisite card
- **Problem:** `## Prerequisites` lists an account and a Space, but step 1 says to open the PostgreSQL Capsule.
- **Rule:** `how_to_format.md`, Prerequisites; `FORMAT.MD`, Check 2.
- **Change:** Add `{type: 'link', href: '/docs/shared/create-a-postgresql-capsule', label: '🛠️ PostgreSQL Capsule', description: 'Create the Capsule first.'}`. Depends on `shared-create-a-postgresql-capsule`.
- **Done when:** The card exists and resolves.

### shared-create-a-postgresql-capsule

- **ID:** shared-create-a-postgresql-capsule
- **Type:** Shared page
- **Title:** Create shared page: create a PostgreSQL Capsule
- **Problem:** The PostgreSQL guides need an existing PostgreSQL Capsule; the earlier run noted `docs/products/database-capsule/postgresql/deploy.md` does not exist.
- **Rule:** `FORMAT.MD`, Check 2; `how_to_format.md`, Prerequisites: each card links to a shared page in `docs/shared/`.
- **Change:** Create `docs/shared/create-a-postgresql-capsule.md` with slug `/shared/create-a-postgresql-capsule`. Outline: Steps: start the capsule wizard from a Space, choose the PostgreSQL database type, Team and Space, choose plan, name the capsule, create it, check the build on **Builds**. Account and Space are linked prerequisites.
- **Done when:** The file exists, has a matching slug, and the prerequisite card in the dependent guides resolves to it.

## Proposed outline

```md
---
slug: "/products/database-capsule/postgresql/backups"
title: "How to Back Up a PostgreSQL Database"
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
2. **Open Backups**: Click the **Backups** tab.
3. **Create a backup**: On **Backups**, click **Create backup**. Wait for **Completed**.
4. **Confirm the backup**: On **Backups**, the backup is listed with a timestamp and is available to restore.

## Troubleshooting

<details> existing entry kept </details>
```