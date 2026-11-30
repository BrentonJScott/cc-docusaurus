# Format report: Configure Your AI Agent

- **Run timestamp:** 2026-11-30-1050
- **Doc file:** `docs/products/agent-capsule/configure.md`
- **Doc type:** how-to (frontmatter `doc_type: how-to`, matches the page)
- **Template used:** `formats/how_to_format.md` (with `formats/writing_style.md`)
- **Feature and goal:** Configure an AI Agent (GOAL: Expect to see updated capsule parameters and environment variables saved)
- **Format check:** fail

Note: `DOCUMENTED_FEATURES.md` is not in the repo, so the goal above comes from the run brief.

## Content list (Check 1)

Heading in brackets is where the item currently sits.

1. Intro sentence, description (not an instruction) [under `# Configure Your AI Agent`]
2. Prerequisite card: 👤 Code Capsules account (`prerequisite`) [## Prerequisites]
3. Prerequisite card: 📦 A Space (`prerequisite`) [## Prerequisites]
4. Prerequisite card: 🛠️ Agent Capsule (`prerequisite`) [## Prerequisites]
5. Step 1, **Open Config**: open the Agent Capsule and click the **Config** tab (`goal`) [## Configure your Agent Capsule]
6. Step 2, **Edit build settings**: edit Build, set Project Path and Run Command, save (`goal`) [## Configure your Agent Capsule]
7. Step 3, **Edit runtime settings**: edit Runtime, set Network Port and Health Check, save (`goal`) [## Configure your Agent Capsule]
8. Step 4, **Set environment variables**: add or edit variables and save (`goal`) [## Configure your Agent Capsule]
9. Step 5, **Update Agent Config**: change the AI provider, model, or API-related settings; the capsule restarts (`remove`) [## Configure your Agent Capsule]
10. Step 6, **Confirm the saved settings**: reload Config; Capsule Parameters and Environment Variables show saved values (`goal`) [## Configure your Agent Capsule]
11. Troubleshooting entry, "Changes did not save" (allowed by template, not a goal instruction) [## Troubleshooting]

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Step 1: doc type | yes | pass | `doc_type: how-to` present and matches a page that walks one task to one goal. |
| Check 1: Content (goal steps) | yes | fail | Step 5 (`remove`) sits inside `## Configure your Agent Capsule`. It is not needed for the goal, which is saved capsule parameters and environment variables. Steps 1 to 4 and 6 are `goal` and reach the goal. The last step shows the saved values. Goal matches the description. |
| Check 2: Prerequisites | yes | pass | Three prerequisites, each one card in `## Prerequisites`, each linked to a page that exists in `docs/shared/` (`create-an-account.md`, `create-a-space.md`, `create-an-agent-capsule.md`). None is explained on the page. |
| Check 3: Links | yes | pass | All three internal links resolve to files in `docs/shared/`. No images. No live product site links. |
| Check 4: Format and style | yes | fail | Rule R19 fails (Step 5 is not needed to reach the goal). All other rules pass. |

### Check 4 rule checklist

Rules are taken only from `how_to_format.md` and `writing_style.md`.

**how_to_format.md**

- R1 (Built-in pieces only; no custom components, CSS, inline `style`, or other files): pass. Only `DocCardList` and plain `<details>`; no `style` props.
- R2 (Sections in order, no others: Title and description, `## Prerequisites`, `## <Verb> your <Thing>`, `## Troubleshooting`): pass. Headings are `## Prerequisites`, `## Configure your Agent Capsule`, `## Troubleshooting`.
- R3 (`import DocCardList from '@theme/DocCardList';` directly after frontmatter): pass.
- R4 (One `#` title): pass. `# Configure Your AI Agent`.
- R5 (One or two sentences under the title repeat the description and match the goal): pass. The sentence matches the description.
- R6 (Nothing between title and `## Prerequisites` except the repeat sentence): pass.
- R7 (Prerequisites is one `<DocCardList items={[...]} />`, one item per prerequisite): pass.
- R8 (Each item `type: 'link'`): pass.
- R9 (`href` is `/docs/shared/<page>`, never the live product site): pass.
- R10 (`label` is one emoji then two to four words): pass. "Code Capsules account" (3), "A Space" (2), "Agent Capsule" (2).
- R11 (`description` is one line): pass.
- R12 (Emoji from the `writing_style.md` table): pass. 👤, 📦, 🛠️.
- R13 (Prerequisites are not explained on the guide page): pass.
- R14 (Steps heading is `## <Verb> your <Thing>`): pass. `## Configure your Agent Capsule`.
- R15 (Steps are one numbered list directly under the heading): pass.
- R16 (Each step title is bold on its own first line): pass. All six steps.
- R17 (No "Step N:" wording): pass. Text absent.
- R18 (Each step description is one to three short sentences, or a short bulleted list for several values on one screen): pass. Steps 1 to 6 are 1, 3, 3, 1, 2, 2 sentences.
- R19 (Steps contain only the actions needed to reach the goal): **fail.** Step 5 reads: "Edit **Agent Config** to change the public AI provider, model, or API-related settings. The capsule restarts with the new configuration." The goal is saved capsule parameters and environment variables, and Agent Config is neither.
- R20 (Each step is one action or one screen; a named screen is in bold): pass. Named screens are bold (**Config**, **Capsule Parameters**, **Environment Variables**).
- R21 (No images, tips, or admonitions in steps): pass. Text absent.
- R22 (Last step ends with the reader seeing the goal): pass. Step 6: "show the values you saved."
- R23 (Troubleshooting has at least one entry): pass.
- R24 (Each entry is one `<details>` block): pass.
- R25 (`<summary>` is one line): pass.
- R26 (Body is one or two sentences): pass. One sentence.
- R27 (Blank line after `</summary>` and before `</details>`): pass.

**writing_style.md**

- W1 (One page is one type): pass. How-to only.
- W2 (Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`): pass.
- W3 (One `#` title; one or two sentences under it repeat the description): pass. Same as R4 and R5.
- W4 (Pages that use cards import `DocCardList` between frontmatter and title): pass.
- W5 (Shared prerequisite pages live in `docs/shared/` and are linked, not repeated): pass.
- W6 (Address the reader as "you"; steps are imperative): pass.
- W7 (No "simply", "just", or "easy"): pass. Text absent.
- W8 (UI labels in bold): pass. Labels such as **Config**, **Capsule Parameters**, and **Save** are bold.
- W9 (Values the reader types or selects are in code format): pass. No typed values are written.
- W10 (Controls named by what they say or do, not colour or position alone): pass. "Click **Edit** next to **Build**" names the control.
- W11 (No UI framework names): pass. Text absent.
- W12 (Cards for lists of links, not bullets): pass.
- W13 (Card title is two to five words): pass.
- W14 (Card description is one line): pass.
- W15 (Emoji from the table): pass.
- W16 (A card needs a link; knowledge without a link goes in a sentence under the cards): pass. No such knowledge line.
- W17 (Numbered-list steps: bold title alone on the first line, blank line, indented description): pass.
- W18 (Troubleshooting is a plain `<details>` block with no `style` prop): pass.
- W19 (Internal links use the docs path): pass.
- W20 (Link text says where the link goes, never "here"): pass. Text absent.
- W21 (No screenshots or other images): pass.

## Tickets

### configure-1: Remove content
- **ID:** configure-1
- **Type:** Remove content
- **Title:** Remove the "Update Agent Config" step from the guide.
- **Problem:** Under `## Configure your Agent Capsule`, step 5 reads "**Update Agent Config**: Edit **Agent Config** to change the public AI provider, model, or API-related settings. The capsule restarts with the new configuration."
- **Rule:** `how_to_format.md`, Steps: "Steps contain only the actions needed to reach the goal." FORMAT.MD, Check 1 (how-to): no `remove` instruction may sit inside `## Steps`.
- **Change:** Delete step 5. Renumber "**Confirm the saved settings**" from 6 to 5.
- **Done when:** The steps list has five items, none mentions Agent Config, and the last item is **Confirm the saved settings**.

### configure-2: Format fix
- **ID:** configure-2
- **Type:** Format fix
- **Title:** Bring configure.md into line with the how-to template.
- **Problem:** Check 4 rule R19 fails. The steps include an action that is not needed for the goal (see configure-1).
- **Rule:** `how_to_format.md`, Steps (R19).
- **Change checklist:**
  - [ ] Remove step 5, as in configure-1. The checklist item is done when configure-1 is done.
- **Done when:** R19 passes on a re-run of the format check.

## Proposed outline

- `---` frontmatter: unchanged (`slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, `doc_type: how-to`)
- `import DocCardList from '@theme/DocCardList';`
- `# Configure Your AI Agent`
- One sentence repeating the description (unchanged)
- `## Prerequisites`: one `DocCardList` with three cards (unchanged)
- `## Configure your Agent Capsule`: numbered steps
  1. **Open Config**
  2. **Edit build settings**
  3. **Edit runtime settings**
  4. **Set environment variables**
  5. **Confirm the saved settings** (renumbered from 6)
- `## Troubleshooting`: one `<details>` block (unchanged)

## Observation (not a finding)

The description and intro sentence say the page covers "agent model settings." Removing step 5 leaves that phrase without a matching step. The description does not contradict the goal, so no ticket is raised for it. A reviewer may want to reword it when fixing configure-1.
