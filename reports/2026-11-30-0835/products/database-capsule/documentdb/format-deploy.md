# Format report: documentdb-deploy

- **Run:** 2026-11-30-0835
- **Doc:** `docs/products/database-capsule/documentdb/deploy.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature:** Deploy a DocumentDB Database
- **Goal:** Expect to see the database capsule building in builds tab
- **Goal source:** the doc's own text (no `## Goal` section; the doc's `description`) plus `reports/2026-11-25-0828/products/database-capsule/documentdb/format-deploy.md`
- **Format check:** fail

## Content list

| # | Label | Heading | Instruction or statement |
|---|---|---|---|
| 1 | goal-statement | title | One-line goal: capsule build in progress on **Builds** |
| 2 | prerequisite | ## Prerequisites | Code Capsules account, linked to `/docs/shared/create-an-account` (exists) |
| 3 | prerequisite | ## Prerequisites | A Space, linked to `/docs/shared/create-a-space` (exists) |
| 4 | goal | ## Deploy your DocumentDB database | 1. Start the capsule wizard: open your Space, **+**, **New Capsule** |
| 5 | goal | ## Deploy your DocumentDB database | 2. Choose **MongoDB Compatible**, Team and Space, **Next** |
| 6 | goal (values unclear) | ## Deploy your DocumentDB database | 3. Choose a **Plan** and configure **CPU**, **RAM**, **Storage**, **Replicas** |
| 7 | goal (value unclear) | ## Deploy your DocumentDB database | 4. Enter a **Capsule Name**, **Create Capsule** |
| 8 | goal | ## Deploy your DocumentDB database | 5. Check the build on **Deploy** > **Builds** |
| 9 | remove (wrong symptom) | ## Troubleshooting | Changes did not save: refresh, confirm Save, rebuild takes minutes |

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | fail | Step 3 does not state the plan, CPU, RAM, storage or replica values, and step 4 gives no capsule name, so values the goal depends on are unclear. Steps reach the goal and the last step says the build is in progress. |
| Check 2: Prerequisites | pass | Account and Space are in `## Prerequisites` and link to existing shared pages. |
| Check 3: Links | pass | Both shared links exist in `docs/shared/`. |
| Check 4: Format and style | fail | Doc type frontmatter missing. Steps 1, 3, 4 and 5 do not start with the screen name in bold (step 1 "Open your Space."). Troubleshooting entry "Changes did not save" describes a Save button that this guide never uses. |

## Tickets

### documentdb-deploy-1

- **ID:** documentdb-deploy-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** The frontmatter of `docs/products/database-capsule/documentdb/deploy.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### documentdb-deploy-2

- **ID:** documentdb-deploy-2
- **Type:** Format fix
- **Title:** State exact values and screen names
- **Problem:** Step 3: "choose a **Plan** and configure **CPU**, **RAM**, **Storage**, and **Replicas**" names no values. Step 4: "Enter a **Capsule Name**" names none.
- **Rule:** `how_to_format.md`, Steps: every value the goal depends on must be stated exactly; start each step with the screen name in bold.
- **Change:** - [ ] In step 3 state the plan and the exact CPU, RAM, storage and replica values to select, with units.
  - [ ] In step 4 give an example capsule name.
  - [ ] Start each step with "On **<Screen>**" (for example "On **Plan & Deploy**, ..."); step 1 should start on the Space screen.
  - [ ] Keep step 5 ending on the build in progress.
- **Done when:** A reader following only the steps selects identical resources and sees the build in progress.

### documentdb-deploy-3

- **ID:** documentdb-deploy-3
- **Type:** Remove content
- **Title:** Replace the unrelated troubleshooting entry
- **Problem:** The only troubleshooting entry is "Changes did not save", copied from a settings guide. There is no Save step in the deploy wizard.
- **Rule:** `how_to_format.md`, Troubleshooting: the symptom must be one the reader can see while following these steps.
- **Change:** Delete the entry and add a deploy-relevant one, for example "The build does not appear on **Builds**" with a one or two sentence cause and fix.
- **Done when:** Troubleshooting entries refer only to symptoms of deploying.

## Proposed outline

```md
---
slug: "/products/database-capsule/documentdb/deploy"
title: "How to Deploy a DocumentDB Database"
description: >-
  Create a MongoDB-compatible DocumentDB Capsule. When you finish, the capsule build is in progress on **Builds**.
doc_type: how-to
doc_version: drift
---

import DocCardList from '@theme/DocCardList';

# <Verb> Your <Thing>

<Same sentences as description.>

## Prerequisites

<DocCardList: 👤 account, 📦 Space>

## <Verb> your <thing>

1. **Start the capsule wizard**: On your Space, click **+** > **New Capsule**.
2. **Choose the type, Team and Space**: choose **MongoDB Compatible**, <Team>, <Space>. Click **Next**.
3. **Choose the plan**: On **Plan & Deploy**, select <Plan>, <CPU>, <RAM>, <Storage>, <Replicas>.
4. **Create the capsule**: Enter <name>, click **Create Capsule**.
5. **Check the build**: On **Deploy** > **Builds**, the build is in progress.

## Troubleshooting

<details> The build does not appear on Builds </details>
```