# Format check: docs/products/database-capsule/mongodb/versions.md

- Run timestamp: 2026-11-30-1050
- Doc file: docs/products/database-capsule/mongodb/versions.md
- Doc type: reference (frontmatter `doc_type: reference` matches the page, which lists facts)
- Template used: formats/reference_format.md, with formats/writing_style.md
- Feature and goal: Supported MongoDB Versions (GOAL: Expect to see each supported version). Note: DOCUMENTED_FEATURES.md is not in the repo, so the goal is taken from the run brief. Reference pages have no goal section, so this is informational only.
- Format check: fail

## Content list (Check 1)

Frontmatter and title:
1. description: "Supported MongoDB major versions on Dedicated and Shared MongoDB Capsules, default provisioning, and allowed upgrade paths on Code Capsules." (under frontmatter, before `# MongoDB Versions`). Label: fact
2. Repeated under `# MongoDB Versions`: same sentence as the description. Label: fact

Under `## Overview`:
3. "MongoDB Capsules run on MongoDB Atlas." Label: **remove** (background about the platform)
4. "Major-version rules differ for Dedicated and Shared clusters." Label: fact
5. "The current MongoDB server version is shown on the **Config** tab under **MongoDB Configuration**." Label: fact

Under `## Dedicated clusters`:
6. Table: 7.0 Supported; 8.0 Supported; latest Supported, automatically upgraded when new versions are released. Label: fact
7. "New Dedicated capsules are provisioned on the latest supported version unless another version is selected during setup." Label: fact

Under `## Shared clusters`:
8. Table: 8.0 Supported. Label: fact
9. "Shared cluster versions cannot be changed from the dashboard." Label: fact

Under `## Upgrade paths`:
10. Table: 7.0 to 8.0 Yes; 8.0 to latest Yes; latest to None, automatic when new versions are released; Any to Earlier, No (downgrades not supported). Label: fact
11. "Major upgrades happen one step at a time." Label: fact
12. "Manual major upgrades are available only on **Dedicated** clusters." Label: fact
13. "Patch releases within a major version are applied by MongoDB Atlas without any action from you." Label: fact

Under `## Related`:
14. Card "Upgrade 7.0 to 8.0", description "Change the version on a Dedicated capsule." Label: fact (describes where the link goes; not an instruction on this page)
15. Card "Monitor MongoDB", description "View usage metrics for your capsule." Label: fact

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content | fail | Item 3 is labelled remove (background). No item is labelled instruction. |
| Check 2: Prerequisites | not applicable | Reference page. |
| Check 3: Links | pass | Both Related targets exist: `docs/products/database-capsule/mongodb/versions/upgrades/7-0-to-8-0.md` and `docs/products/database-capsule/mongodb/monitor.md`. The Upgrade paths table link points to the same upgrade page. No images. No live-site links. |
| Check 4: Format and style | fail | R4 and R14 fail. See checklist. |

## Check 4 checklist (reference_format.md and writing_style.md)

- R1 (reference_format.md, Sections: order Title/description, Overview, Subject, Examples optional, Related): pass. Doc text: `## Overview`, `## Dedicated clusters`, `## Shared clusters`, `## Upgrade paths`, `## Related`.
- R2 (reference_format.md, Title and description: one `#` title, one or two sentences on what the page lists): pass. Doc text: `# MongoDB Versions`, then one sentence.
- R3 (reference_format.md, Overview: no steps, no opinions, no marketing): pass. Doc text: Overview has no steps, opinion or marketing.
- R4 (reference_format.md, Overview: "The one or two facts that apply to everything on the page."): fail. Doc text: `## Overview` has three facts: "MongoDB Capsules run on MongoDB Atlas." / "Major-version rules differ for Dedicated and Shared clusters." / "The current MongoDB server version is shown on the **Config** tab under **MongoDB Configuration**."
- R5 (reference_format.md, Subject sections: one `##` per subject, mostly a table): pass. Doc text: three subject sections, each with a table.
- R6 (reference_format.md, Subject sections: values in a table): pass. Doc text: Dedicated, Shared and Upgrade paths values are in tables.
- R7 (reference_format.md, Subject sections: same columns in same order where subjects allow): pass. Doc text: Dedicated and Shared both `Version | Status`. Upgrade paths is a different subject.
- R8 (reference_format.md, Subject sections: each value must have its unit): pass. Doc text: versions (7.0, 8.0, latest) are identifiers, not quantities. Doubtful, so pass.
- R9 (reference_format.md, Subject sections: never include steps): pass. Doc text: text absent (no steps).
- R10 (reference_format.md, Examples: optional; one-line scenario, working, result if present): pass. Doc text: text absent (no Examples section).
- R11 (reference_format.md, Related: must be one DocCardList of two to five cards): pass. Doc text: one `DocCardList` with two cards.
- R12 (reference_format.md, Related: each card's description says in a few words why to go there): pass. Doubtful, so pass. Doc text: "Change the version on a Dedicated capsule." / "View usage metrics for your capsule."
- R13 (reference_format.md, template frontmatter keys slug, title, description, sidebar_label, doc_version): pass. Doc text: all present and non-empty (`doc_version: drift`).
- R14 (reference_format.md, Template: `title: "<Subject> Reference"`): fail. Doc text: `title: "Supported MongoDB Versions"`.
- R15 (reference_format.md, Template: `# <Subject>`): pass. Doc text: `# MongoDB Versions`.
- R16 (reference_format.md, Template: one-line description repeated under the title): pass. Doc text: the same sentence appears under `# MongoDB Versions`.
- R17 (reference_format.md, Template: `import DocCardList` directly after frontmatter): pass. Doc text: `import DocCardList from '@theme/DocCardList';` on line 11.
- R18 (writing_style.md, Every doc: frontmatter has slug, title, description, sidebar_label, doc_version: drift): pass. Doc text: all present.
- R19 (writing_style.md, Every doc: one `#` title; one or two sentences repeat the description directly under it): pass. Doc text: as R2 and R16.
- R20 (writing_style.md, Every doc: shared prerequisite pages live in docs/shared/; never repeat their steps): pass. Doc text: text absent (no prerequisites on this page).
- R21 (writing_style.md, Words: address the reader as "you"): pass. Doc text: "without any action from you."
- R22 (writing_style.md, Words: short sentences; no "simply," "just," "easy"): pass. Doc text: text absent.
- R23 (writing_style.md, Words: UI labels in bold exactly as on screen): pass. Doc text: **Config**, **MongoDB Configuration**, **Dedicated**.
- R24 (writing_style.md, Words: values the reader types or selects in code format): pass. Doc text: no typed input. "another version is selected during setup" is doubtful, so pass.
- R25 (writing_style.md, Words: don't name UI frameworks): pass. Doc text: text absent.
- R26 (writing_style.md, Page pieces: lists of links are a DocCardList, not bullets): pass. Doc text: Related is a DocCardList; no link bullets.
- R27 (writing_style.md, Page pieces: card format `{type: 'link', href, label, description}`): pass. Doc text: both cards use this shape.
- R28 (writing_style.md, Page pieces: card title two to five words): pass. Doc text: "Upgrade 7.0 to 8.0" (4 words), "Monitor MongoDB" (2 words).
- R29 (writing_style.md, Page pieces: card description one line): pass. Doc text: both one line.
- R30 (writing_style.md, Page pieces: a card needs a link): pass. Doc text: both have `href`.
- R31 (writing_style.md, Page pieces: steps as numbered lists, bold title, no "Step N:"): not applicable, pass. Doc text: no steps.
- R32 (writing_style.md, Page pieces: troubleshooting as collapsed `<details>` blocks): not applicable, pass. Doc text: no Troubleshooting section.
- R33 (writing_style.md, Page pieces: no custom components, CSS, inline style props, or other files): pass. Doc text: none present.
- R34 (writing_style.md, Links: internal links use the docs path, never the live site): pass. Doc text: `/docs/products/database-capsule/mongodb/versions/upgrades/7-0-to-8-0/`, `/docs/products/database-capsule/mongodb/monitor`.
- R35 (writing_style.md, Links: link text says where the link goes, never "here"): pass. Doc text: "7.0 to 8.0", "Monitor MongoDB".
- R36 (writing_style.md, Links: no screenshots or images): pass. Doc text: text absent.

## Tickets

### versions-1: Format fix
- **ID**: versions-1
- **Type**: Format fix
- **Title**: Rename the page title to the Reference pattern
- **Problem**: Frontmatter has `title: "Supported MongoDB Versions"`.
- **Rule**: `reference_format.md`, Template: `title: "<Subject> Reference"` (R14).
- **Change**: Checklist:
  - [ ] Change the frontmatter to `title: "MongoDB Versions Reference"`. The subject is the `#` title, `MongoDB Versions`. Leave the H1, description and sidebar_label unchanged.
- **Done when**: The frontmatter `title` is `<the # title> Reference`, and this check's R14 passes.

### versions-2: Remove content
- **ID**: versions-2
- **Type**: Remove content
- **Title**: Delete the Atlas background sentence from Overview
- **Problem**: `## Overview` begins "MongoDB Capsules run on MongoDB Atlas." This is background (Check 1 item 3, labelled remove). It also makes the Overview three facts (R4).
- **Rule**: `reference_format.md`, Check 1 Reference: content labelled `remove` must be deleted. `reference_format.md`, Overview: "The one or two facts that apply to everything on the page" (R4).
- **Change**: Delete "MongoDB Capsules run on MongoDB Atlas." from `## Overview`. Keep "Major-version rules differ for Dedicated and Shared clusters." and "The current MongoDB server version is shown on the **Config** tab under **MongoDB Configuration**." Leave the Atlas mention in the Upgrade paths bullet unchanged.
- **Done when**: `## Overview` has two facts and no background sentence, and R4 passes on re-check.

## Proposed outline

- Frontmatter: slug, title `MongoDB Versions Reference`, description, sidebar_label `Versions`, doc_version `drift`, doc_type `reference`
- `import DocCardList from '@theme/DocCardList';`
- `# MongoDB Versions`, then the description sentence
- `## Overview`: the two facts (major-version rules; where to see the current version)
- `## Dedicated clusters`: table (Version, Status); bullet on provisioning
- `## Shared clusters`: table (Version, Status); bullet on changes
- `## Upgrade paths`: table (From, To, Allowed, Guide); bullets on one-step upgrades, manual upgrades on Dedicated only, and patch releases
- `## Related`: DocCardList with the two existing cards
