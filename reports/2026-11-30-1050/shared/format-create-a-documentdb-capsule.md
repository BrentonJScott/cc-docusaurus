# Format report: Create a DocumentDB Capsule

- **Run timestamp:** 2026-11-30-1050
- **Doc file:** `docs/shared/create-a-documentdb-capsule.md`
- **Doc type:** How-to guide (frontmatter `doc_type: how-to` matches the page)
- **Template used:** `formats/how_to_format.md`, with `formats/writing_style.md`
- **Feature:** Create a DocumentDB Capsule (no `DOCUMENTED_FEATURES.MD` entry; taken from the title)
- **Goal:** Create a MongoDB-compatible DocumentDB Capsule so you have a database to configure. (taken from the description)
- **Format check:** fail

## Content list

Check 1 labels for a How-to guide: goal, prerequisite, or remove.

1. Card "👤 Code Capsules account" (links `/docs/shared/create-an-account`): prerequisite. Under `## Prerequisites`.
2. Card "📦 A Space" (links `/docs/shared/create-a-space`): prerequisite. Under `## Prerequisites`.
3. **Start the capsule wizard**: goal. Under `## Create your DocumentDB Capsule`.
4. **Choose MongoDB Compatible**: goal. Under `## Create your DocumentDB Capsule`.
5. **Choose plan and resources**: goal. Under `## Create your DocumentDB Capsule`.
6. **Create the capsule**: goal. Under `## Create your DocumentDB Capsule`.
7. **Check the build**: goal. Ends with "The database capsule build is in progress." Under `## Create your DocumentDB Capsule`.
8. Troubleshooting entry "The build does not appear on Builds": troubleshooting fix, in the section the template requires. Under `## Troubleshooting`.

## Check results

| Check | Applies to How-to guide | Status | Reason |
|---|---|---|---|
| Check 1: Content (goal steps) | yes | pass | Goal steps 3 to 7 are inside `## Create your DocumentDB Capsule`. No prerequisite or remove items are inside steps. Step 7 says the build is in progress. The description states what the reader has at the end. |
| Check 2: Prerequisites | yes | pass | Both prerequisites are cards in `## Prerequisites` and link to shared pages. Both pages exist (see Check 3). |
| Check 3: Links | yes | pass | `/docs/shared/create-an-account` matches `docs/shared/create-an-account.md` (slug `/shared/create-an-account`). `/docs/shared/create-a-space` matches `docs/shared/create-a-space.md` (slug `/shared/create-a-space`). No images. No live product-site links. |
| Check 4: Format and style | yes | fail | One rule fails (R37). See checklist. |

## Check 4 checklist

Rule source is noted as file and line. Doubtful rules are marked pass with the reason.

**how_to_format.md**

- R1 (line 7): Don't add custom components, CSS, inline `style` props, or other files. pass. No custom components, no `style` props.
- R2 (line 37): Sections in order, no others: Title and description, `## Prerequisites`, `## <Verb> your <Thing>`, `## Troubleshooting`. pass. Headings are `## Prerequisites`, `## Create your DocumentDB Capsule`, `## Troubleshooting`.
- R3 (line 46): No Goal, Screenshots, Setup, Next steps, or Video guides sections. pass. None present.
- R4 (line 65): Import `DocCardList` directly after the frontmatter. pass. Line 11: `import DocCardList from '@theme/DocCardList';`.
- R5 (line 67): One `#` title. pass. Line 13: `# Create a DocumentDB Capsule`.
- R6 (line 67): One or two sentences under the title repeat the description and match the goal. pass. Line 15 matches the description on line 5.
- R7 (line 68): Nothing between title and `## Prerequisites` except the description. pass. Only the description sentence sits there.
- R8 (line 73): Prerequisites are one `<DocCardList items={[...]} />` with one item per prerequisite. pass. Lines 19 to 24, two items.
- R9 (line 74): `type` is always `'link'`. pass. Both items.
- R10 (line 75): `href` is `/docs/shared/<page>`, never the live product site. pass. Lines 21 and 22.
- R11 (line 76): `label` is one emoji, then two to four words. pass. "Code Capsules account" is 3 words. "A Space" is 2 words.
- R12 (line 77): `description` is one line. pass. Lines 21 and 22.
- R13 (line 78): Same emoji for the same prerequisite as the `writing_style.md` table. pass. 👤 and 📦 are in the table.
- R14 (line 79): Prerequisites are not explained on the guide page. pass. Only card text.
- R15 (line 84): Steps heading is `## <Verb> your <Thing>`. pass. Line 27: `## Create your DocumentDB Capsule`.
- R16 (line 85): Steps are one numbered list directly under the heading. pass. Lines 28 to 46.
- R17 (line 86): Each item has a bold title alone on its first line, with no "Step N:". pass. Lines 28, 32, 36, 40, 44.
- R18 (line 86): Titles are short imperative phrases. pass. "Start the capsule wizard", "Choose plan and resources", "Create the capsule", "Check the build". Step 2 title is also imperative.
- R19 (line 87): Each description is one to three short sentences, or a short bulleted list. pass. Step 2 has 2 sentences. Step 5 has 2 sentences. The others have 1.
- R20 (line 88): Steps contain only actions needed to reach the goal. pass.
- R21 (line 89): Each step is one action or one screen, and a named screen is in bold. pass (doubtful). Step 5 chains open, select, and open on the Deploy tab's Builds view, which reads as one screen. Named screens **Capsule Details** and **Plan & Deploy** are bold.
- R22 (line 90): No images, tips, or admonitions in steps. pass.
- R23 (line 91): Last step ends with the reader seeing the goal. pass. Line 46: "The database capsule build is in progress."
- R24 (line 95): At least one Troubleshooting entry. pass. Line 50.
- R25 (line 96): Each entry is one `<details>` block. pass. Lines 50 to 55.
- R26 (line 97): `<summary>` is the symptom, one line. pass. Line 51.
- R27 (line 98): Body is one or two sentences, cause then fix. pass. Line 53 has 2 sentences.
- R28 (line 99): Blank line after `</summary>` and before `</details>`. pass. Lines 52 and 54.

**writing_style.md**

- R29 (line 10): One page is one type. pass. Only How-to content.
- R30 (line 13): Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`. pass. Lines 2 to 7.
- R31 (line 14): One `#` title, with one or two sentences directly under it that repeat the description. pass. Lines 13 and 15.
- R32 (line 15): Pages that use cards import `DocCardList` between the frontmatter and the title. pass. Line 11.
- R33 (line 16): Shared prerequisite pages are in `docs/shared/`, linked and not repeated. pass. Both exist.
- R34 (line 19): Address the reader as "you." Steps are imperative. pass. "In your Space, click..." and similar.
- R35 (line 20): Short sentences and plain words. Don't use "simply," "just," or "easy." pass. None of the three words appear.
- R36 (line 21): UI labels in bold, exactly as on screen. pass (doubtful). Screen names and controls are bold: **New Capsule**, **Capsule Details**, **Plan & Deploy**, **Plan**, **CPU**, **RAM**, **Storage**, **Replicas**, **Capsule Name**, **Create Capsule**, **Deploy**, **Builds**. "MongoDB Compatible" is an option value and is covered by R37, not by this rule.
- R37 (line 22): Put values the reader types or selects in code format. **fail**. Line 34: "select MongoDB Compatible" is a value the reader selects and is not in code format. Also line 28: "Choose MongoDB Compatible" in the step 2 title.
- R38 (line 23): Name UI controls by what they say or do, not by colour or position alone. pass. "click **+**" is named by its symbol, not by position or colour.
- R39 (line 24): Don't name UI frameworks. pass.
- R40 (line 29): Prerequisites and Next steps and Related are a `DocCardList`, not bullets. pass.
- R41 (line 29): Each card is `{type: 'link', href, label, description}`. pass.
- R42 (line 30): Card title is two to five words, description is one line. pass.
- R43 (line 31): Card emoji comes from the table. pass. 👤 and 📦.
- R44 (line 45): A card has a link. pass.
- R45 (lines 46 to 52): Step items have a bold title alone on the first line, a blank line, then an indented description, with no "Step N:" heading. pass.
- R46 (lines 53 to 62): Troubleshooting entries are plain `<details>` with no `style` prop. pass.
- R47 (line 65): Internal links use the docs path, never a live-site URL. pass.
- R48 (line 66): Link text says where the link goes, never "here." pass. Card labels name the target.
- R49 (line 67): No screenshots or other images. pass.

## Tickets

### create-a-documentdb-capsule-1

- **Type:** Format fix
- **Title:** Put the selected option in code format in step 2
- **Problem:** Under `## Create your DocumentDB Capsule`, step 2 reads "**Choose MongoDB Compatible**" as its title. Its description reads "On **Capsule Details**, select MongoDB Compatible, your Team, and Space. Click **Next**." The option the reader selects is not in code format.
- **Rule:** `formats/writing_style.md`, Words: "Put values the reader types or selects in code format" (R37, line 22).
- **Change:**
  - [ ] In the step 2 title, change `Choose MongoDB Compatible` to `` Choose `MongoDB Compatible` ``.
  - [ ] In the step 2 description, change `select MongoDB Compatible` to `select `MongoDB Compatible``.
- **Done when:** Both occurrences of "MongoDB Compatible" in step 2 are in code format, and no other text in the doc changes. Check 4 R37 then passes.

## Proposed outline

Outline for the rewrite, following `how_to_format.md` sections. Only the change above is needed to pass.

- **Title and description:** frontmatter (`slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, `doc_type: how-to`), `import DocCardList`, `# Create a DocumentDB Capsule`, and the description sentence.
- **## Prerequisites:** one `DocCardList` with two items: "👤 Code Capsules account" (`/docs/shared/create-an-account`) and "📦 A Space" (`/docs/shared/create-a-space`).
- **## Create your DocumentDB Capsule:** numbered steps 1 to 5, titled "Start the capsule wizard", "Choose `MongoDB Compatible`", "Choose plan and resources", "Create the capsule", and "Check the build". Step 5 ends with the build in progress.
- **## Troubleshooting:** one `<details>` entry, "The build does not appear on Builds".
