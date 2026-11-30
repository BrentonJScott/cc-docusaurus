# Format report: create-a-mongodb-capsule

- **Run timestamp:** 2026-11-30-1050
- **Doc file:** `docs/shared/create-a-mongodb-capsule.md`
- **Doc type:** how-to (frontmatter `doc_type: how-to`, matches the page: one task, one goal)
- **Template used:** `formats/how_to_format.md` (plus `formats/writing_style.md`)
- **Feature:** Create a MongoDB Capsule (not in DOCUMENTED_FEATURES.MD; taken from the title)
- **Goal:** Expect to see the database capsule build in progress (taken from the description and last step)
- **Format check:** fail

## Content list (Check 1)

| # | Instruction or statement | Label | Heading |
|---|---|---|---|
| 1 | "Create a MongoDB Capsule so you have a database to monitor or upgrade." | intro (goal statement) | Title and description |
| 2 | Card: "👤 Code Capsules account". "Sign up and open your Personal Team." | prerequisite | Prerequisites |
| 3 | Card: "📦 A Space". "Create a Space to deploy into." | prerequisite | Prerequisites |
| 4 | "In your Space, click **+** and select **New Capsule**." | goal | Create your MongoDB Capsule (step 1) |
| 5 | "On **Capsule Details**, choose the MongoDB database type (Dedicated or Shared), your Team, and your Space. Click **Next**." | goal | Create your MongoDB Capsule (step 2) |
| 6 | "Choose a plan and a MongoDB version. Click **Next**." | goal | Create your MongoDB Capsule (step 3) |
| 7 | "Enter a **Capsule Name** and click **Create Capsule**." | goal | Create your MongoDB Capsule (step 4) |
| 8 | "Open the capsule and select the **Deploy** tab, then open **Builds**. The database capsule build is in progress." | goal (end state) | Create your MongoDB Capsule (step 5) |
| 9 | "The capsule was not created. Return to the wizard, confirm you entered a **Capsule Name**, and click **Create Capsule**." | troubleshooting fix (allowed section) | Troubleshooting |

## Check results

### Check 1: Content (How-to goal steps): pass
- Goal instructions (items 4 to 8) are all under `## Create your MongoDB Capsule`.
- No prerequisite or remove instruction sits inside `## Create your MongoDB Capsule`.
- Step 5 states the goal end state ("build is in progress").
- `## Goal` section not present (not part of the template). Description matches the goal.
- Item 9 repeats a goal action inside Troubleshooting. Troubleshooting entries carry a fix by template design, and this is treated as a troubleshooting fix, not a separate goal instruction. Doubtful, so pass.

### Check 2: Prerequisites: pass
- Both prerequisites (items 2 and 3) are in `## Prerequisites` as cards, and neither is explained on the page.
- `/docs/shared/create-an-account` exists as `docs/shared/create-an-account.md`.
- `/docs/shared/create-a-space` exists as `docs/shared/create-a-space.md`.

### Check 3: Links: pass
- Both internal links resolve to existing pages in `docs/`. No images. No live product site links.

### Check 4: Format and style (checklist)

**how_to_format.md**

| Rule | Template line | Result | Decided by |
|---|---|---|---|
| R1 | Built-in pieces only: DocCardList for prerequisites, `<details>` for troubleshooting; no custom components, CSS, inline `style`, or other files | pass | Only DocCardList and `<details>` are used, no `style` props |
| R2 | Sections in this order and no others: title and description, `## Prerequisites`, `## <Verb> your <Thing>`, `## Troubleshooting` | pass | Headings are `## Prerequisites`, `## Create your MongoDB Capsule`, `## Troubleshooting` |
| R3 | No other sections (no Goal, Screenshots, Setup, Next steps, Video guides) | pass | text absent |
| R4 | `import DocCardList from '@theme/DocCardList';` directly after frontmatter | pass | `import DocCardList from '@theme/DocCardList';` on line 11 |
| R5 | One `#` title | pass | `# Create a MongoDB Capsule` |
| R6 | One or two sentences under the title repeating the description, stating what the reader sees at the end, matching the goal | pass | "Create a MongoDB Capsule so you have a database to monitor or upgrade." matches the description |
| R7 | Nothing between title and `## Prerequisites` (no images, tips, admonitions) | pass | Nothing between them |
| R8 | Prerequisites are one `<DocCardList items={[...]} />`, one item per prerequisite | pass | One DocCardList, two items |
| R9 | Item `type` is always `'link'` | pass | `type: 'link'` on both items |
| R10 | `href` is a shared page as `/docs/shared/<page>`, never the live site | pass | `/docs/shared/create-an-account`, `/docs/shared/create-a-space` |
| R11 | `label` is one emoji then two to four words | pass | "👤 Code Capsules account" (3 words), "📦 A Space" (2 words) |
| R12 | `description` is one line | pass | Both single lines |
| R13 | Prerequisites are not explained on the guide page | pass | Descriptions are one line each |
| R14 | Heading is `## <Verb> your <Thing>` | pass | `## Create your MongoDB Capsule` |
| R15 | Steps are one numbered list directly under the heading | pass | One list, items 1 to 5 |
| R16 | Each item: bold title alone on its first line | pass | `**Start the capsule wizard**` and the other four titles |
| R17 | Description indented under the item: one to three short sentences, or a bulleted list when several values are entered on one screen | pass | Step 1: 1 sentence. Step 2: 2 sentences. Step 3: 2 sentences. Step 4: 1 sentence. Step 5: 2 sentences |
| R18 | No "Step N:" | pass | text absent |
| R19 | Steps contain only the actions needed to reach the goal | pass | Steps 1 to 5 all lead to the build |
| R20 | Each step is one action or one screen | pass | Step 2 is one screen (Capsule Details) |
| R21 | A step on a screen with a visible name names that screen in bold | pass | `On **Capsule Details**`; `**Deploy**` tab; `**Builds**`. Steps 1, 3, 4 name no screen, so the rule does not arise |
| R22 | Steps must not contain images, tips, or admonitions | pass | text absent |
| R23 | Last step ends with the reader seeing the goal | pass | Step 5: "The database capsule build is in progress." |
| R24 | Troubleshooting has at least one entry | pass | One `<details>` entry |
| R25 | Each entry is one `<details>` block | pass | One block |
| R26 | `<summary>` is the symptom, one line | pass | `<summary>The build does not appear on Builds</summary>` |
| R27 | Body is one or two sentences: cause then fix | pass | "The capsule was not created. Return to the wizard, confirm you entered a **Capsule Name**, and click **Create Capsule**." (2 sentences) |
| R28 | Blank line after `</summary>` and before `</details>` | pass | Blank lines present on both sides |
| R29 | Frontmatter keys present and non-empty (template keys: slug, title, description, sidebar_label, doc_version: drift) | pass | All present; `doc_version: drift` |

**writing_style.md**

| Rule | Result | Decided by |
|---|---|---|
| W1 | One page is one type | pass | Single how-to task |
| W2 | Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift` | pass | All present |
| W3 | One `#` title; one or two sentences under it repeat the description | pass | Line 15 repeats line 5 |
| W4 | Pages with cards import `DocCardList` between frontmatter and title | pass | Line 11 |
| W5 | Shared prerequisite pages live in `docs/shared/`; link them, never repeat their steps | pass | This page is in `docs/shared/`; prerequisites are linked |
| W6 | Address the reader as "you"; write steps in the imperative | pass | "your Space", "your Team", "Click **Next**", "Choose a plan" |
| W7 | No "simply", "just", "easy" | pass | grep: no matches |
| W8 | UI labels in bold, exactly as on screen | pass | Named UI labels are bold; the option names in step 2 are covered by W9 |
| W9 | Values the reader types or selects are in code format | **fail** | "choose the MongoDB database type (Dedicated or Shared)" in step 2 under `## Create your MongoDB Capsule`. `Dedicated` and `Shared` are selected values, not in code format |
| W10 | Name UI controls by what they say or do, not colour or position alone | pass | "click **+**", "**New Capsule**", "**Next**" |
| W11 | Don't name UI frameworks | pass | text absent |
| W12 | Page pieces match the patterns; no custom components, CSS, inline `style`, or other files | pass | Only DocCardList, numbered list, `<details>` |
| W13 | Prerequisites and related links are a DocCardList of cards, not bullets; card format `{type, href, label, description}` | pass | Both cards use the format |
| W14 | Card title two to five words; description one line | pass | "Code Capsules account" (3), "A Space" (2); one line each |
| W15 | A card needs a link; anything without one goes in a sentence under the cards | pass | Both cards link |
| W16 | Steps: bold title alone on the first line, blank line, description indented; no "Step N:" | pass | Same as R16 to R18 |
| W17 | Troubleshooting: collapsed plain `<details>` with `<summary>`, no `style` prop | pass | Plain `<details>` |
| W18 | Internal links use the docs path, never the live product site | pass | `/docs/shared/...` |
| W19 | Link text says where the link goes, never "here" | pass | "Code Capsules account", "A Space" |
| W20 | No screenshots or other images | pass | text absent |

Not checked, per FORMAT.MD: card emoji choice (the emoji table is not checked).

## Tickets

### create-a-mongodb-capsule-1
- **Type:** Format fix
- **Title:** Format the database type options as code values
- **Problem:** Under `## Create your MongoDB Capsule`, step 2 reads "choose the MongoDB database type (Dedicated or Shared)". `Dedicated` and `Shared` are values the reader selects, and they are not in code format.
- **Rule:** `formats/writing_style.md`, Words: "Put values the reader types or selects in code format."
- **Change:** Put the two option names in code format in step 2, so it reads "choose the MongoDB database type (`Dedicated` or `Shared`)". Leave the rest of step 2 unchanged.
- **Done when:** Step 2 shows `Dedicated` and `Shared` in code format, and no other value in the page is changed.

## Proposed outline (how-to template)

- Title and description: `# Create a MongoDB Capsule`, then the one-sentence description (unchanged).
- `## Prerequisites`: one DocCardList with the two existing cards (unchanged).
- `## Create your MongoDB Capsule`: numbered steps 1 to 5 (unchanged, except step 2 per create-a-mongodb-capsule-1).
- `## Troubleshooting`: one `<details>` entry (unchanged).
