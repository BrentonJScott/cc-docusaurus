# Format report: Configure a DocumentDB Database

- Run timestamp: 2026-11-30-1050
- Doc file: docs/products/database-capsule/documentdb/configure.md
- Doc type: how-to (from `doc_type` frontmatter; matches the page)
- Template used: formats/how_to_format.md (plus formats/writing_style.md)
- Feature and goal: Configure a DocumentDB Database (GOAL: Expect to see updated database settings saved)
- Format check: fail

## Content list (Check 1)

1. Have a Code Capsules account. Under `## Prerequisites`. Label: prerequisite.
2. Have a Space. Under `## Prerequisites`. Label: prerequisite.
3. Have a DocumentDB Capsule created. Under `## Prerequisites`. Label: prerequisite.
4. Open the DocumentDB Capsule and select the **Config** tab. Under `## Configure your DocumentDB database`, step 1 **Open Config**. Label: goal.
5. On **Config**, click **Edit**, change the database settings, and click **Save**. Under `## Configure your DocumentDB database`, step 2 **Edit database settings**. Label: goal.
6. Reload the page and return to **Config**. The updated database settings are saved. Under `## Configure your DocumentDB database`, step 3 **Confirm the saved settings**. Label: goal (last step, reader sees the goal).
7. Refresh the Capsule page and confirm you clicked **Save** on the correct section. Some changes start a rebuild or redeploy. Under `## Troubleshooting`, entry "Changes did not save". Label: troubleshooting (template-required, not a goal step).

Intro line under the title (not an instruction): "Update database settings for a DocumentDB Capsule on the Config tab. When you finish, your updated settings are saved."

## Check results

| Check | Applies to how-to | Status | Reason |
|---|---|---|---|
| Check 1: Content (goal steps) | yes | pass | All goal instructions (items 4 to 6) are under `## Configure your DocumentDB database`. No prerequisite or remove instruction is inside Steps. Step 3 ends with the reader seeing the saved settings. The description matches the goal. |
| Check 2: Prerequisites | yes | pass | All three prerequisites are in `## Prerequisites` as links to `/docs/shared/` pages. The shared pages `create-an-account`, `create-a-space` and `create-a-documentdb-capsule` exist in `docs/shared/`. No prerequisite is explained on the page. |
| Check 3: Links | yes | pass | The three internal links resolve to existing pages in `docs/shared/`. The page has no images. |
| Check 4: Format and style | yes (`how_to_format.md`, `writing_style.md`) | fail | Rule W7 fails: the UI label **Config** is not bold in the intro line. See the checklist below. |

## Check 4 checklist

Source of each rule: `how_to_format.md` (H), `writing_style.md` (W).

- R1 (H, Built-in pieces only; no custom components, CSS, inline `style` props, or other files): pass. Text absent: no custom component, `style` prop or extra file. Only `DocCardList` and `<details>` are used.
- R2 (H, Sections table; the four sections in this order): pass. Title and description, `## Prerequisites`, `## Configure your DocumentDB database`, `## Troubleshooting`, in that order.
- R3 (H, "No other sections: no Goal, Screenshots, Setup, Next steps, or Video guides"): pass. Text absent: none of these headings appear.
- R4 (H, Title and description: import the card list directly after the frontmatter): pass. `import DocCardList from '@theme/DocCardList';` on line 11.
- R5 (H, The page must have one `#` title): pass. One title: `# Configure Your DocumentDB Database`.
- R6 (H, One or two sentences under the title repeat the description and match the goal): pass. Two sentences, matching the goal.
- R7 (H, Nothing between the title and `## Prerequisites` except none of images, tips, or admonitions): pass. Text absent.
- R8 (H, Prerequisites is one `<DocCardList items={[...]} />` with one item per prerequisite): pass. One DocCardList with three items.
- R9 (H, Each item `type: 'link'`): pass. All three items.
- R10 (H, `href` is `/docs/shared/<page>`): pass. All three hrefs use `/docs/shared/`.
- R11 (H, `label` is one emoji then two to four words): pass. "Code Capsules account" (3), "A Space" (2), "DocumentDB Capsule" (2).
- R12 (H, `description` is one line): pass. Each description is one line.
- R13 (H and W, emoji from the writing_style table): pass. 👤 Create an account, 📦 Create a project or workspace, 🛠️ How-to guide.
- R14 (H, Don't explain a prerequisite on the guide page): pass. Text absent.
- R15 (H, Steps heading is `## <Verb> your <Thing>`): pass. `## Configure your DocumentDB database`.
- R16 (H, Steps are one numbered list directly under the heading): pass. Items 1 to 3 directly under the heading.
- R17 (H and W, each item has a bold title alone on its first line, a short imperative): pass. **Open Config**, **Edit database settings**, **Confirm the saved settings**.
- R18 (H and W, no "Step N:"): pass. Text absent.
- R19 (H, description is one to three short sentences, or a short bulleted list): pass. Step 1: 1 sentence. Step 2: 1 sentence. Step 3: 2 sentences.
- R20 (H, steps contain only actions needed for the goal): pass. All three steps are on the path to the saved settings.
- R21 (H, each step is one action or one screen; a visible screen is named in bold): pass. All steps happen on **Config**, which is bolded. Judgment: one screen per step is not settled by a test, so it passes.
- R22 (H, steps must not contain images, tips, or admonitions): pass. Text absent.
- R23 (H, the last step ends with the reader seeing the goal): pass. "The updated database settings are saved."
- R24 (H, Troubleshooting has at least one entry): pass. One entry.
- R25 (H, each entry is one `<details>` block): pass. One block.
- R26 (H, `<summary>` is the symptom in one line): pass. "Changes did not save".
- R27 (H, body is one or two sentences, the cause and then the fix): pass. Two sentences. The first sentence is the fix and the second is a cause. This order cannot be settled by the decision tests, so it passes.
- R28 (H, blank line after `</summary>` and before `</details>`): pass. Both blank lines present.
- R29 (H template and W, frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`): pass. All present. `doc_version: drift` is set.
- R30 (W, one `#` title; one or two sentences directly under it repeat the description): pass. Same as R5 and R6.
- R31 (W, pages that use cards import `DocCardList` between the frontmatter and the title): pass. Same as R4.
- R32 (W, shared prerequisite pages live in `docs/shared/`; link them, never repeat their steps): pass. The three pages exist and the doc does not repeat their steps.
- R33 (W, address the reader as "you" and write steps in the imperative): pass. Step titles and step 1 and step 2 are imperative. Step 3 has one result sentence, which is not a step action.
- R34 (W, short sentences, plain words; no "simply", "just", or "easy"): pass. Text absent of those three words. Sentence length is subjective.
- R35 (W, UI labels in bold exactly as on screen): fail. Quoted text, body line 15: "Update database settings for a DocumentDB Capsule on the Config tab." The UI label **Config** is not bold. Every other UI label in the body is bold.
- R36 (W, values the reader types or selects in code format): pass. Text absent: the reader types or selects no values.
- R37 (W, name UI controls by what they say or do, not colour or position): pass. Text absent of colour or position references.
- R38 (W, don't name UI frameworks): pass. Text absent.
- R39 (W, cards for lists of links; title two to five words; description one line; emoji from the table): pass. Same as R8 to R13.
- R40 (W, numbered steps: bold title alone on its first line, blank line, then description): pass. Same as R17 and R18.
- R41 (W, troubleshooting is a plain `<details>` block with no `style` prop): pass. Same as R1 and R25.
- R42 (W, internal links use the docs path, never the live product site): pass. All links use `/docs/shared/`.
- R43 (W, link text says where the link goes, never "here"): pass. Text absent.
- R44 (W, no screenshots or other images): pass. Text absent.

## Tickets

### configure-1: Bold the UI label Config in the intro line

- **ID**: configure-1
- **Type**: Format fix
- **Title**: Bold the UI label Config in the intro line.
- **Problem**: Under `# Configure Your DocumentDB Database`, the body line reads "Update database settings for a DocumentDB Capsule on the Config tab." The UI label **Config** is not bold. Step 1 and the other steps bold it (for example "select the **Config** tab").
- **Rule**: `writing_style.md`, Words: "Put UI labels in bold, exactly as they appear on screen." Checklist R35.
- **Change**: In `docs/products/database-capsule/documentdb/configure.md`, line 15, change "on the Config tab" to "on the **Config** tab". Leave the frontmatter `description` on line 5 as it is.
- **Done when**: The body line under the title shows **Config** in bold, and Check 4 rule R35 passes on re-run.

## Proposed outline

Each `##` heading in template order, with what goes under it. Do not write the full doc from this outline.

- `# Configure Your DocumentDB Database`
  - One sentence line repeating the description (keep the bold fix from configure-1 on **Config**).
- `## Prerequisites`
  - One `DocCardList` with three cards: 👤 Code Capsules account (`/docs/shared/create-an-account`), 📦 A Space (`/docs/shared/create-a-space`), 🛠️ DocumentDB Capsule (`/docs/shared/create-a-documentdb-capsule`).
- `## Configure your DocumentDB database`
  - 1. **Open Config**: open the DocumentDB Capsule and select the **Config** tab.
  - 2. **Edit database settings**: on **Config**, click **Edit**, change the settings, and click **Save**.
  - 3. **Confirm the saved settings**: reload the page and return to **Config**; the updated settings are saved.
- `## Troubleshooting`
  - `<details>` "Changes did not save": one line for the symptom, then the cause and the fix in one or two sentences.
