# Format report: versions

- **Run:** 2026-11-30-0835
- **Doc:** `docs/products/database-capsule/mongodb/versions.md`
- **Doc type:** Reference
- **Template:** `formats/reference_format.md`
- **Format check:** fail

## Content list

| # | Label | Heading | Instruction or statement |
|---|---|---|---|
| 1 | fact | title/intro | Supported versions on Dedicated and Shared clusters |
| 2 | fact | ## Overview | Capsules run on MongoDB Atlas; rules differ by cluster; version shown on **Config** |
| 3 | fact | ## Dedicated clusters | 7.0, 8.0, latest supported; latest auto-upgrades; new capsules default to latest |
| 4 | fact | ## Shared clusters | 8.0 supported; version cannot be changed from the dashboard |
| 5 | fact | ## Upgrade paths | Table of allowed upgrades; one step at a time; manual upgrades only on Dedicated; patch releases automatic |
| 6 | instruction | ## Upgrade paths | "Major upgrades are difficult to reverse, so take a manual backup first." |
| 7 | remove | ## Upgrade paths | "Major upgrades are difficult to reverse" (advice/background) |
| 8 | remove | ## Upgrade paths | "Applications may see short connection interruptions" (background; belongs in the upgrade guide) |
| 9 | fact | ## Related | Cards to the upgrade guide and Monitor guide |

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (facts only) | fail | "take a manual backup first" is an instruction; "Major upgrades are difficult to reverse" and the connection-interruption sentence are background. |
| Check 2: Prerequisites | not applicable | not applicable to Reference pages |
| Check 3: Links | pass | `/docs/products/database-capsule/mongodb/versions/upgrades/7-0-to-8-0` and `/docs/products/database-capsule/mongodb/monitor` exist; `## Related` has two links. No images. |
| Check 4: Format and style | pass | Sections follow the Reference template in order (Overview, subjects, Related); tables are used. Only issue is the missing `doc_type`. |

## Tickets

### versions-1

- **ID:** versions-1
- **Type:** Add doc type
- **Title:** Add `doc_type: reference` to frontmatter
- **Problem:** The frontmatter of `docs/products/database-capsule/mongodb/versions.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: reference` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: reference`.

### versions-2

- **ID:** versions-2
- **Type:** Move to another doc
- **Title:** Move the backup instruction to the upgrade guide
- **Problem:** Under `## Upgrade paths`: "Major upgrades are difficult to reverse, so take a manual backup first." This tells the reader what to do.
- **Rule:** `reference_format.md`, Subject sections: never include steps; `FORMAT.MD`, Check 1: each `instruction` raises a Move to another doc ticket.
- **Change:** Delete the sentence. The How-to guide `docs/products/database-capsule/mongodb/versions/upgrades/7-0-to-8-0.md` already covers the backup (see `7-0-to-8-0-2` for moving it to Prerequisites). Keep the upgrade guide linked in `## Related`.
- **Done when:** The page has no instruction to the reader and `## Related` links the upgrade guide.

### versions-3

- **ID:** versions-3
- **Type:** Remove content
- **Title:** Remove background sentences
- **Problem:** Under `## Upgrade paths`: "Major upgrades are difficult to reverse" and "The capsule status shows **Updating** while the new version is applied. Applications may see short connection interruptions."
- **Rule:** `FORMAT.MD`, Check 1: remove opinion and background from a Reference.
- **Change:** Delete the reversibility sentence. Either delete the interruption sentence or reduce it to a fact in the table (for example a **Status during upgrade** column with `Updating`); detail belongs in the upgrade guide.
- **Done when:** Only facts remain under `## Upgrade paths`.

## Proposed outline

```md
---
slug: "/products/database-capsule/mongodb/versions"
title: "Supported MongoDB Versions"
description: >-
  Supported MongoDB major versions on Dedicated and Shared MongoDB Capsules, default provisioning and allowed upgrade paths.
sidebar_label: Versions
doc_type: reference
doc_version: drift
---

import DocCardList from '@theme/DocCardList';

# MongoDB Versions

<Same sentences as description.>

## Overview

Capsules run on MongoDB Atlas. Rules differ for Dedicated and Shared clusters. Current version shown on **Config**.

## Dedicated clusters

Table: Version | Status (7.0, 8.0, latest) and default-provisioning bullet.

## Shared clusters

Table: Version | Status (8.0) and the dashboard-change bullet.

## Upgrade paths

Table: From | To | Allowed | Guide. Bullets (facts only): one step at a time; Dedicated only; patch releases automatic.

## Related

<DocCardList: Upgrade 7.0 to 8.0, Monitor MongoDB>
```