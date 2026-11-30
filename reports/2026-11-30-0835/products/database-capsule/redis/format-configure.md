# Format report: redis-configure

- **Run:** 2026-11-30-0835
- **Doc:** `docs/products/database-capsule/redis/configure.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature:** Configure a Redis Database
- **Goal:** Expect to see updated database settings saved
- **Goal source:** the doc's own text (no `## Goal` section; the doc's `description`) plus `reports/2026-11-25-0828/products/database-capsule/redis/format-configure.md`
- **Format check:** fail

## Content list

| # | Label | Heading | Instruction or statement |
|---|---|---|---|
| 1 | goal-statement | title | One-line goal: updated settings are saved |
| 2 | prerequisite | ## Prerequisites | Code Capsules account, linked to `/docs/shared/create-an-account` (exists) |
| 3 | prerequisite | ## Prerequisites | A Space, linked to `/docs/shared/create-a-space` (exists) |
| 4 | prerequisite (missing) | (none) | An existing Redis Capsule is needed but is not listed |
| 5 | remove | ## Configure your Redis database | 1. Open Details: select the **Details** tab |
| 6 | remove | ## Configure your Redis database | 2. View connection details: click **Show** in **Connection Details** |
| 7 | remove | ## Configure your Redis database | 3. Rename the capsule: **Edit**, then **Save** |
| 8 | goal | ## Configure your Redis database | 4. Open Config: select the **Config** tab |
| 9 | goal (values unclear) | ## Configure your Redis database | 5. Edit database settings: click **Edit**, change the settings you need, **Save** |
| 10 | goal | ## Configure your Redis database | 6. Confirm the saved settings |
| 11 | goal (troubleshooting) | ## Troubleshooting | Changes did not save |

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | fail | Steps 1-3 (Details tab, connection details, rename) are not needed for the goal "updated database settings saved" but sit inside the steps. Step 5 says "the database settings you need" without naming a setting, so the values the goal depends on are unclear. The last step does show the goal. |
| Check 2: Prerequisites | fail | an existing Redis Capsule is needed but is not a listed prerequisite, and no page exists to link it to. |
| Check 3: Links | pass | `/docs/shared/create-an-account`, `/docs/shared/create-a-space` exist in `docs/shared/`; no other internal links. |
| Check 4: Format and style | fail | Doc type frontmatter missing. Steps heading `## Configure your Redis database` uses a lowercase product name. Steps do not follow "start the description with the screen's name in bold" (for example step 1 `Open Details`). Heading and sections otherwise match the template. |

## Tickets

### redis-configure-1

- **ID:** redis-configure-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter
- **Problem:** The frontmatter of `docs/products/database-capsule/redis/configure.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### redis-configure-2

- **ID:** redis-configure-2
- **Type:** Remove content
- **Title:** Remove connection details and rename steps
- **Problem:** Steps 1-3 under `## Configure your Redis database` (**Open Details**, **View connection details**, **Rename the capsule**) are not needed to save updated database settings. The `description` also promises "Update connection details".
- **Rule:** `FORMAT.MD`, Check 1: `remove` instructions must not sit in `## Steps`.
- **Change:** Delete steps 1-3 and renumber. Remove "connection details" from `description` and the intro so they match the goal (updated database settings saved). If viewing connection details or renaming is a separate feature, give each its own How-to guide.
- **Done when:** The steps start at the **Config** tab and the description mentions only database settings.

### redis-configure-3

- **ID:** redis-configure-3
- **Type:** Format fix
- **Title:** Make the configure steps specific and fix style
- **Problem:** Step 5 says "change the database settings you need"; the steps do not say which settings are available. The heading uses `Redis` in lowercase.
- **Rule:** `how_to_format.md`, Steps: every value the goal depends on must be stated exactly; heading and screen-name rules.
- **Change:** - [ ] Rename the heading to `## Configure your Redis database`.
  - [ ] In the settings step, start with "On **Config**, click **Edit**" and name the setting to change, with an exact example value.
  - [ ] Start the other steps with the screen name in bold (for example "On **Capsule Details**, ...").
  - [ ] Keep the last step ending on the saved settings being shown.
- **Done when:** Every step names its screen, the changed setting and value are explicit, and the heading matches the template.

### redis-configure-4

- **ID:** redis-configure-4
- **Type:** Move to prerequisites
- **Title:** Add a Redis Capsule prerequisite card
- **Problem:** The guide assumes an existing Redis Capsule but `## Prerequisites` only lists an account and a Space.
- **Rule:** `how_to_format.md`, Prerequisites: `href` is the shared page that explains how to do it; `FORMAT.MD`, Check 2.
- **Change:** Add or repoint the card to `/docs/shared/create-a-redis-capsule` (label `🛠️ Redis Capsule`, description "Create the Capsule first."). See ticket `shared-create-a-redis-capsule` (defined in this report).
- **Done when:** The card href is a `/docs/shared/` page that exists.

### shared-create-a-redis-capsule

- **ID:** shared-create-a-redis-capsule
- **Type:** Shared page
- **Title:** Create shared page: create a Redis Capsule
- **Problem:** The Redis configure guide assumes an existing Redis Capsule, and no deploy guide or shared page exists for it.
- **Rule:** `FORMAT.MD`, Check 2; `how_to_format.md`, Prerequisites: each card links to a shared page in `docs/shared/`.
- **Change:** Create `docs/shared/create-a-redis-capsule.md` with slug `/shared/create-a-redis-capsule`. Outline: Steps: start the capsule wizard from a Space, choose the Redis database type, Team and Space, choose plan, name the capsule, create it, check the build on **Builds**. Account and Space are linked prerequisites.
- **Done when:** The file exists, has a matching slug, and the prerequisite card in the dependent guides resolves to it.

## Proposed outline

```md
---
slug: "/products/database-capsule/redis/configure"
title: "How to Configure a Redis Database"
description: >-
  Change the database settings of a Redis Capsule. When you finish, your updated settings are saved.
sidebar_label: Configure
doc_type: how-to
doc_version: drift
---

import DocCardList from '@theme/DocCardList';

# Configure Your Redis Database

<Same sentences as description.>

## Prerequisites

<DocCardList: 👤 account, 📦 Space, 🛠️ Redis Capsule (/docs/shared/create-a-redis-capsule)>

## Configure your Redis database

1. **Open Config**: On the Capsule, select the **Config** tab.
2. **Edit the settings**: On **Config**, click **Edit**, change <named setting> to <value>, click **Save**.
3. **Confirm the saved settings**: On **Config**, the updated settings are shown.

## Troubleshooting

<details> Changes did not save: refresh and confirm Save was clicked </details>
```