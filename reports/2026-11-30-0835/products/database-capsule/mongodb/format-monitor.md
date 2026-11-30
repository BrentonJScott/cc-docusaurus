# Format report: monitor

- **Run:** 2026-11-30-0835
- **Doc:** `docs/products/database-capsule/mongodb/monitor.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature:** Monitor a MongoDB Database
- **Goal:** Expect to see usage metrics for the database capsule
- **Goal source:** the doc's own text (no `## Goal` section; the doc's `description`) plus `reports/2026-11-25-0828/products/database-capsule/mongodb/format-monitor.md`
- **Format check:** fail

## Content list

| # | Label | Heading | Instruction or statement |
|---|---|---|---|
| 1 | goal-statement | title | One-line goal: usage metrics visible on **Metrics** |
| 2 | prerequisite | ## Prerequisites | Code Capsules account, linked to `/docs/shared/create-an-account` (exists) |
| 3 | prerequisite | ## Prerequisites | A Space, linked to `/docs/shared/create-a-space` (exists) |
| 4 | prerequisite (missing) | (none) | An existing MongoDB Capsule is needed but is not listed |
| 5 | goal | ## Monitor your MongoDB database | 1. Open the Capsule |
| 6 | goal | ## Monitor your MongoDB database | 2. Open **Metrics**; CPU, memory and request charts load |
| 7 | goal / remove | ## Monitor your MongoDB database | 3. Confirm usage metrics. "Change the time range if the UI offers one" is optional and hedged (remove); the charts are visible (goal) |
| 8 | goal (troubleshooting) | ## Troubleshooting | Metrics show no data |

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | fail | Step 3 includes "Change the time range if the UI offers one", which is not needed for the goal and hedges on what the UI shows. The last step does state the charts are visible. |
| Check 2: Prerequisites | fail | An existing MongoDB Capsule is a prerequisite but has no card. See `shared-create-a-mongodb-capsule` (defined in this report). |
| Check 3: Links | pass | Both shared links exist in `docs/shared/`. |
| Check 4: Format and style | fail | Doc type frontmatter missing. Two blank lines before `## Monitor your MongoDB database`. Steps 1 and 3 do not start with the screen name in bold. |

## Tickets

### monitor-1

- **ID:** monitor-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** The frontmatter of `docs/products/database-capsule/mongodb/monitor.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### monitor-2

- **ID:** monitor-2
- **Type:** Remove content
- **Title:** Remove the optional time-range instruction
- **Problem:** Step 3 under `## Monitor your MongoDB database`: "Change the time range if the UI offers one."
- **Rule:** `FORMAT.MD`, Check 1: `remove` instructions must not be in `## Steps`.
- **Change:** Delete that sentence so step 3 says only that the CPU, memory and request charts are visible on **Metrics**.
- **Done when:** Step 3 has no optional or hedged instruction.

### monitor-3

- **ID:** monitor-3
- **Type:** Move to prerequisites
- **Title:** Add a MongoDB Capsule prerequisite card
- **Problem:** `## Prerequisites` lists only an account and a Space, but step 1 says "select the MongoDB Capsule".
- **Rule:** `how_to_format.md`, Prerequisites: list everything the reader needs first; `FORMAT.MD`, Check 2.
- **Change:** Add `{type: 'link', href: '/docs/shared/create-a-mongodb-capsule', label: '🛠️ MongoDB Capsule', description: 'Create the Capsule first.'}`. Depends on `shared-create-a-mongodb-capsule`.
- **Done when:** The card exists and resolves.

### monitor-4

- **ID:** monitor-4
- **Type:** Format fix
- **Title:** Fix spacing and screen-name openers
- **Problem:** Two blank lines before the steps heading; steps 1 and 3 open without a screen name.
- **Rule:** `how_to_format.md`, Steps.
- **Change:** - [ ] Remove the extra blank line.
  - [ ] Start step 1 with "On your **Space**" and step 3 with "On **Metrics**".
- **Done when:** Layout matches the template and each step names its screen.

### shared-create-a-mongodb-capsule

- **ID:** shared-create-a-mongodb-capsule
- **Type:** Shared page
- **Title:** Create shared page: create a MongoDB Capsule
- **Problem:** MongoDB guides (monitor, upgrade) need an existing MongoDB Capsule, and no deploy guide or shared page exists for it.
- **Rule:** `FORMAT.MD`, Check 2; `how_to_format.md`, Prerequisites: each card links to a shared page in `docs/shared/`.
- **Change:** Create `docs/shared/create-a-mongodb-capsule.md` with slug `/shared/create-a-mongodb-capsule`. Outline: Steps: start the capsule wizard from a Space, choose the MongoDB database type (Dedicated or Shared), Team and Space, choose plan and version, name the capsule, create it, check the build on **Builds**. Account and Space are linked prerequisites.
- **Done when:** The file exists, has a matching slug, and the prerequisite card in the dependent guides resolves to it.

## Proposed outline

```md
---
slug: "/products/database-capsule/mongodb/monitor"
title: "How to Monitor a MongoDB Database"
description: >-
  View usage metrics for your MongoDB Capsule. When you finish, CPU, memory and request charts on **Metrics** show usage.
doc_type: how-to
doc_version: drift
---

import DocCardList from '@theme/DocCardList';

# <Verb> Your <Thing>

<Same sentences as description.>

## Prerequisites

<DocCardList: 👤 account, 📦 Space, 🛠️ MongoDB Capsule (/docs/shared/create-a-mongodb-capsule)>

## <Verb> your <thing>

1. **Open the Capsule**: On your Space, select the MongoDB Capsule.
2. **Open Metrics**: Click the **Metrics** tab. The CPU, memory and request charts show usage for the capsule.

## Troubleshooting

<details> Metrics show no data </details>
```