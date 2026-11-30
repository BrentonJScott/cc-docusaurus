# Format report: docs/products/docker-capsule/monitor.md

- Run timestamp: 2026-11-30-1133
- Doc file: docs/products/docker-capsule/monitor.md
- Doc type: how-to (declared: missing)
- Template used: formats/how_to_format.md
- Feature and goal: Monitor a Docker Container (GOAL: Expect to see usage metrics on the Metrics tab)
- Format check: fail

## Content list (Check 1)

1. Under `# Monitor metrics`, before Prerequisites: "View usage metrics for your Docker Capsule on the **Metrics** tab." Label: description (matches goal).
2. `## Prerequisites`: card "👤 Code Capsules account". Label: prerequisite.
3. `## Prerequisites`: card "📦 A Space". Label: prerequisite.
4. `## Prerequisites`: card "🛠️ Docker Capsule". Label: prerequisite.
5. `## View metrics`, step 1 "**Open the Capsule**": "Open the Space and select the Docker Capsule." Label: goal.
6. `## View metrics`, step 2 "**Open Metrics**": "Click the **Metrics** tab. CPU, memory, and request charts load for the capsule." Label: goal.
7. `## View metrics`, step 3 "**Confirm usage data**": "Change the time range if the UI offers one. Values update for the selected period." Label: remove (optional, not needed to reach the goal).
8. `## Troubleshooting`: "Metrics show no data" entry. Not a step; troubleshooting content, not labelled.

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content | yes | fail | Item 7 is labelled `remove` and sits inside `## View metrics`. |
| Check 2: Prerequisites | yes | fail | Card 4 links to a How-to guide (`/products/docker-capsule/git/deploy`), not a page in `docs/shared/`. Cards 2 and 3 link to `docs/shared/` pages that do not exist. |
| Check 3: Links | yes | fail | `/docs/shared/create-an-account` and `/docs/shared/create-a-space` point to files that do not exist (`docs/shared/` is missing). `/docs/shared/create-a-docker-capsule` is not present either. The how-to link target `docs/products/docker-capsule/git/deploy.md` exists. No images. |
| Check 4: Format and style | yes | fail | Rules R1 to R46 below; failing rules R3, R10, R18, R29, R42, R46. |

### Check 4 checklist (how_to_format.md, writing_style.md, FORMAT.md)

- R1 (how_to_format.md line 7, "Don't add custom components, CSS, inline style props, or other files"): pass. Only Markdown, DocCardList and details are used; no `style` prop.
- R2 (how_to_format.md line 37, sections in order and no others): pass. Order is Title, Prerequisites, View metrics, Troubleshooting.
- R3 (how_to_format.md line 84, Steps heading must be `## <Verb> your <Thing>`): fail. Text: `## View metrics`. Pattern requires "your <Thing>".
- R4 (how_to_format.md line 65, import DocCardList directly after frontmatter): pass. Text: `import DocCardList from '@theme/DocCardList';`.
- R5 (how_to_format.md line 66, one `#` title): pass. Text: `# Monitor metrics`.
- R6 (how_to_format.md line 67, one or two sentences under title repeat description and match goal): pass. Wording differs from the frontmatter description, but it states the goal (usage metrics on the Metrics tab).
- R7 (how_to_format.md line 68, nothing between title and Prerequisites): pass.
- R8 (how_to_format.md line 73, Prerequisites is one DocCardList): pass.
- R9 (how_to_format.md line 75, type always 'link'): pass.
- R10 (how_to_format.md line 75, href is a shared page `/docs/shared/<page>`): fail. Text: `href: '/products/docker-capsule/git/deploy'`, plus `/docs/shared/create-an-account` and `/docs/shared/create-a-space`, which do not exist.
- R11 (how_to_format.md line 76, label is one emoji then two to four words): pass.
- R12 (how_to_format.md line 77, description is one line): pass.
- R13 (how_to_format.md line 78, same emoji per prerequisite from the writing_style.md table): pass.
- R14 (how_to_format.md line 79, don't explain a prerequisite on the page): pass.
- R15 (how_to_format.md line 86, bold title on the first line of each step): pass. Steps 1 to 3.
- R16 (how_to_format.md line 86, no "Step N:"): pass. Text absent.
- R17 (how_to_format.md line 87, description is one to three short sentences): pass. Sentence counts 1, 2, 2.
- R18 (how_to_format.md line 88, steps contain only actions needed for the goal): fail. Text: "**Confirm usage data** ... Change the time range if the UI offers one." Optional, not needed to reach the goal.
- R19 (how_to_format.md line 89, one action per step; visible screen named in bold): pass. Text: "**Metrics** tab" is bold.
- R20 (how_to_format.md line 90, no images, tips or admonitions in steps): pass.
- R21 (how_to_format.md line 91, last step ends with the reader seeing the goal): pass. Last step ends "Values update for the selected period."
- R22 (how_to_format.md line 95, at least one troubleshooting entry): pass.
- R23 (how_to_format.md line 96, each entry is one details block): pass.
- R24 (how_to_format.md line 97, summary is one line): pass.
- R25 (how_to_format.md line 98, body is one or two sentences, cause then fix): pass. Two sentences.
- R26 (how_to_format.md line 99, blank line after summary and before `</details>`): pass.
- R27 (how_to_format.md template, frontmatter keys slug, title, description, sidebar_label, doc_version: drift; writing_style.md line 13): pass. All keys present, `doc_version: drift`.
- R28 (writing_style.md line 15, pages with cards import DocCardList): pass.
- R29 (writing_style.md line 16, shared prerequisite pages live in `docs/shared/` and are linked): fail. `docs/shared/` does not exist. Two of three links point to missing pages.
- R30 (writing_style.md line 19, address reader as "you"; imperative steps): pass.
- R31 (writing_style.md line 20, no "simply", "just", "easy"): pass. Text absent.
- R32 (writing_style.md line 21, UI labels in bold): pass. **Metrics**.
- R33 (writing_style.md line 22, typed or selected values in code format): pass. Text absent.
- R34 (writing_style.md line 23, name controls by what they say): pass.
- R35 (writing_style.md line 24, don't name UI frameworks): pass.
- R36 (writing_style.md line 29, cards for lists of links; import once after frontmatter): pass.
- R37 (writing_style.md line 30, card title two to five words; description one line): pass.
- R38 (writing_style.md line 31, emoji from the table): pass. 👤, 📦, 🛠️ are all in the table.
- R39 (writing_style.md line 45, a card needs a link): pass.
- R40 (writing_style.md line 46, bold title alone on its first line, blank line, indented description): pass.
- R41 (writing_style.md line 53, troubleshooting is a plain details block with no style prop): pass.
- R42 (writing_style.md line 65, internal links use the docs path such as `/docs/...`): fail. Text: `href: '/products/docker-capsule/git/deploy'` has no `/docs` prefix.
- R43 (writing_style.md line 66, link text never "here"): pass.
- R44 (writing_style.md line 67, no screenshots or images): pass.
- R45 (writing_style.md line 10, one page is one type): pass.
- R46 (FORMAT.MD, doc type frontmatter must declare `doc_type`): fail. Frontmatter (lines 1 to 8) has no `doc_type`.

## Tickets

### monitor-1: Add doc type
- **Type**: Add doc type
- **Title**: Add doc_type to the frontmatter
- **Problem**: The frontmatter (lines 1 to 8) has no `doc_type`.
- **Rule**: FORMAT.MD, Doc type frontmatter (R46).
- **Change**: Add `doc_type: how-to` to the frontmatter.
- **Done when**: The frontmatter contains `doc_type: how-to`.

### monitor-2: Fix the Steps heading and the prerequisite links
- **Type**: Format fix
- **Title**: Bring the steps heading and prerequisite links into line with the template
- **Problem**: `## View metrics` does not match `## <Verb> your <Thing>`. The third prerequisite card links to `/products/docker-capsule/git/deploy`, which is a How-to guide and is missing the `/docs` prefix.
- **Rule**: how_to_format.md, Steps (R3); how_to_format.md, Prerequisites (R10); writing_style.md, Links and images (R42).
- **Change**:
  - [ ] Change the heading `## View metrics` to `## View your metrics`.
  - [ ] Change the third prerequisite card's `href` to the shared page created in `shared-create-a-docker-capsule`, as `/docs/shared/create-a-docker-capsule`. Do not link to `/products/docker-capsule/git/deploy`.
- **Done when**: The heading matches `## <Verb> your <Thing>`, and every prerequisite card links to a `/docs/shared/` page that exists.

### monitor-3: Remove the optional time-range step
- **Type**: Remove content
- **Title**: Remove step 3 "Confirm usage data" from the steps
- **Problem**: Step 3 "**Confirm usage data**" under `## View metrics` says "Change the time range if the UI offers one. Values update for the selected period." It is optional and not needed to reach the goal.
- **Rule**: how_to_format.md, Steps (R18): steps contain only the actions needed to reach the goal. Check 1 labels it `remove`.
- **Change**: Delete step 3 and its description. Step 2 becomes the last step.
- **Done when**: `## View your metrics` has two numbered steps, and the last step ends with the charts loading on the Metrics tab.

### shared-create-an-account
- **Type**: Shared page
- **Title**: Create docs/shared/create-an-account.md
- **Problem**: The first prerequisite card links to `/docs/shared/create-an-account`. `docs/shared/` does not exist.
- **Rule**: how_to_format.md, Prerequisites (R8, R10); writing_style.md, Every doc (R29).
- **Change**: Create `docs/shared/create-an-account.md`, slug `/docs/shared/create-an-account`. Outline: sign up for a Code Capsules account and open the Personal Team.
- **Done when**: The file exists at that path and the link resolves.

### shared-create-a-space
- **Type**: Shared page
- **Title**: Create docs/shared/create-a-space.md
- **Problem**: The second prerequisite card links to `/docs/shared/create-a-space`. `docs/shared/` does not exist.
- **Rule**: how_to_format.md, Prerequisites (R8, R10); writing_style.md, Every doc (R29).
- **Change**: Create `docs/shared/create-a-space.md`, slug `/docs/shared/create-a-space`. Outline: create a Space to deploy into.
- **Done when**: The file exists at that path and the link resolves.

### shared-create-a-docker-capsule
- **Type**: Shared page
- **Title**: Create docs/shared/create-a-docker-capsule.md
- **Problem**: The third prerequisite card links to a How-to guide, `/products/docker-capsule/git/deploy`. A How-to guide must link prerequisites to a shared page, and no such page exists.
- **Rule**: how_to_format.md, Prerequisites (R10); FORMAT.MD, Check 2.
- **Change**: Create `docs/shared/create-a-docker-capsule.md`, slug `/docs/shared/create-a-docker-capsule`. Outline: create a Docker Capsule in a Space. Take the creation steps from the existing Docker Capsule deploy guide at `docs/products/docker-capsule/git/deploy.md` when writing the page. This doc does not copy them.
- **Done when**: The file exists at that path and the third card links to it.

## Proposed outline

- `---` frontmatter: slug `/products/docker-capsule/monitor`, title, description, sidebar_label `Monitor`, doc_version `drift`, and `doc_type: how-to`.
- `import DocCardList from '@theme/DocCardList';`
- `# Monitor metrics`
  - One sentence: View usage metrics for your Docker Capsule on the **Metrics** tab.
- `## Prerequisites`
  - DocCardList: 👤 Code Capsules account (`/docs/shared/create-an-account`), 📦 A Space (`/docs/shared/create-a-space`), 🛠️ Docker Capsule (`/docs/shared/create-a-docker-capsule`).
- `## View your metrics`
  1. **Open the Capsule**: Open the Space and select the Docker Capsule.
  2. **Open Metrics**: Click the **Metrics** tab. CPU, memory, and request charts load for the capsule.
- `## Troubleshooting`
  - `<details>` "Metrics show no data": cause and fix, as the current entry.

## Notes

- Shared page tickets are listed first so the pull request can pick them up first. This doc cannot pass Check 2 until they exist.
- I did not read `reports/` or open pull requests, as instructed, so I did not check for existing shared-page tickets. The three shared-page tickets above are raised because the pages are missing from `docs/shared/`.
