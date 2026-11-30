# Format report: 7-0-to-8-0

- **Run:** 2026-11-30-0835
- **Doc:** `docs/products/database-capsule/mongodb/versions/upgrades/7-0-to-8-0.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature:** Upgrade MongoDB 7.0 to 8.0
- **Goal:** Expect to see the database running on version 8.0
- **Goal source:** the doc's own text (no `## Goal` section; the doc's `description`) plus `reports/2026-11-25-0828/products/database-capsule/mongodb/versions/upgrades/format-7-0-to-8-0.md`
- **Format check:** fail

## Content list

| # | Label | Heading | Instruction or statement |
|---|---|---|---|
| 1 | goal-statement | title | One-line goal: capsule **Running** and **MongoDB Configuration** shows **8.0** |
| 2 | prerequisite | ## Prerequisites | Code Capsules account, linked to `/docs/shared/create-an-account` (exists) |
| 3 | prerequisite | ## Prerequisites | A Space, linked to `/docs/shared/create-a-space` (exists) |
| 4 | prerequisite (wrong target) | ## Prerequisites | MongoDB 7.0 capsule, linked to `/docs/products/database-capsule/mongodb/versions` (a Reference page, not a shared page) |
| 5 | goal | ## Upgrade your MongoDB database | 1. Open your Dedicated MongoDB Capsule |
| 6 | prerequisite | ## Upgrade your MongoDB database | 1. "Take a manual backup first" |
| 7 | remove | ## Upgrade your MongoDB database | 1. "because applications may see short connection interruptions while the capsule shows **Updating**" |
| 8 | goal | ## Upgrade your MongoDB database | 2. On **Config**, **MongoDB Configuration**: **Edit**, select `8.0`, save, confirm |
| 9 | goal | ## Upgrade your MongoDB database | 3. Wait until the status is **Running** |
| 10 | goal | ## Upgrade your MongoDB database | 4. **MongoDB Configuration** shows **8.0** |
| 11 | remove | ## Upgrade your MongoDB database | 4. "Run `db.version()` ... and review your application logs for driver or query errors" |
| 12 | goal (troubleshooting) | ## Troubleshooting | The capsule stays on Updating |

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | fail | Step 1 contains a prerequisite (manual backup) and an explanation. Step 4 adds `db.version()` and application-log review, which are not needed to see 8.0 on **MongoDB Configuration**. Values (`8.0`, **Running**) are stated and the last step reaches the goal. |
| Check 2: Prerequisites | fail | The manual backup is not in `## Prerequisites`. The "MongoDB 7.0 capsule" card links to the Reference page `.../mongodb/versions`, not a shared page; an existing Dedicated 7.0 capsule needs `shared-create-a-mongodb-capsule` (defined in `reports/2026-11-30-0835/products/database-capsule/mongodb/format-monitor.md`). No shared page for backups exists: `shared-back-up-a-mongodb-database` (defined in this report). |
| Check 3: Links | pass | Shared links and `/docs/products/database-capsule/mongodb/versions` exist. |
| Check 4: Format and style | fail | Doc type frontmatter missing. Step 1 has an explanatory clause; steps 1 and 3 do not start with the screen name in bold; steps 1 and 4 hold more than one to three short sentences. |

## Tickets

### 7-0-to-8-0-1

- **ID:** 7-0-to-8-0-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** The frontmatter of `docs/products/database-capsule/mongodb/versions/upgrades/7-0-to-8-0.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### 7-0-to-8-0-2

- **ID:** 7-0-to-8-0-2
- **Type:** Move to prerequisites
- **Title:** Move the backup and the 7.0 capsule into Prerequisites
- **Problem:** Step 1: "Take a manual backup first, because applications may see short connection interruptions...". The prerequisite card `🛠️ MongoDB 7.0 capsule` links to the Reference page `/docs/products/database-capsule/mongodb/versions`.
- **Rule:** `how_to_format.md`, Prerequisites and Steps; `FORMAT.MD`, Check 2.
- **Change:** - [ ] Delete the backup sentence from step 1 and add a card `💾 Manual backup taken` linking `/docs/shared/back-up-a-mongodb-database`.
  - [ ] Repoint the capsule card to `/docs/shared/create-a-mongodb-capsule` and label it `🛠️ Dedicated MongoDB 7.0 Capsule`.
  - [ ] See `shared-create-a-mongodb-capsule` (in `mongodb/format-monitor.md`) and `shared-back-up-a-mongodb-database`.
- **Done when:** Both cards link to existing shared pages and step 1 only opens the capsule.

### 7-0-to-8-0-3

- **ID:** 7-0-to-8-0-3
- **Type:** Remove content
- **Title:** Remove explanation and verification extras
- **Problem:** Step 1: "because applications may see short connection interruptions while the capsule shows **Updating**". Step 4: "Run `db.version()` to confirm `8.0`, and review your application logs for driver or query errors."
- **Rule:** `FORMAT.MD`, Check 1: `remove` content must not be in the steps.
- **Change:** Delete both. Step 4 ends on **MongoDB Configuration** showing **8.0**. The interruption fact stays in `versions.md` as a table fact if needed.
- **Done when:** Steps contain only actions needed to reach 8.0.

### 7-0-to-8-0-4

- **ID:** 7-0-to-8-0-4
- **Type:** Format fix
- **Title:** Apply step style rules
- **Problem:** Steps 1 and 3 do not start with a screen name; step 1 mixes opening with a warning.
- **Rule:** `how_to_format.md`, Steps: one to three sentences, start with the screen in bold.
- **Change:** - [ ] Step 1: "On your **Space**, open your Dedicated MongoDB Capsule."
  - [ ] Step 3: "On **Config**, wait until the status is **Running**."
  - [ ] Step 4 ends: "**MongoDB Configuration** shows **8.0**."
- **Done when:** Each step starts with its screen and has one to three sentences.

### shared-back-up-a-mongodb-database

- **ID:** shared-back-up-a-mongodb-database
- **Type:** Shared page
- **Title:** Create shared page: back up a MongoDB database
- **Problem:** The upgrade guide tells the reader to take a manual backup first, and no MongoDB backup page exists.
- **Rule:** `FORMAT.MD`, Check 2; `how_to_format.md`, Prerequisites: each card links to a shared page in `docs/shared/`.
- **Change:** Create `docs/shared/back-up-a-mongodb-database.md` with slug `/shared/back-up-a-mongodb-database`. Outline: Open the MongoDB Capsule, open the backup control, create a manual backup, wait until it is completed. Content is moved from step 1 of `7-0-to-8-0.md`; confirm exact UI labels against the dashboard.
- **Done when:** The file exists, has a matching slug, and the prerequisite card in the dependent guides resolves to it.

## Proposed outline

```md
---
slug: "/products/database-capsule/mongodb/versions/upgrades/7-0-to-8-0"
title: "How to Upgrade MongoDB 7.0 to 8.0"
description: >-
  Upgrade a Dedicated MongoDB Capsule from 7.0 to 8.0. When you finish, the capsule is **Running** and **MongoDB Configuration** shows **8.0**.
doc_type: how-to
doc_version: drift
---

import DocCardList from '@theme/DocCardList';

# <Verb> Your <Thing>

<Same sentences as description.>

## Prerequisites

<DocCardList: 👤 account, 📦 Space, 🛠️ Dedicated MongoDB 7.0 Capsule, 💾 Manual backup taken>

## <Verb> your <thing>

1. **Open the capsule**: On your Space, open the Dedicated MongoDB Capsule.
2. **Start the version change**: On **Config**, in **MongoDB Configuration**, click **Edit**, select `8.0`, save, confirm.
3. **Wait for the rollout**: Wait until the status is **Running**.
4. **Confirm version 8.0**: **MongoDB Configuration** shows **8.0**.

## Troubleshooting

<details> The capsule stays on Updating </details>
```