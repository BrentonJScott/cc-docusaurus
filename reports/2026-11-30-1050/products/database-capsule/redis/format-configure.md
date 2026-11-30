# Format report: Configure Your Redis Database

- **Run timestamp:** 2026-11-30-1050
- **Doc file:** `docs/products/database-capsule/redis/configure.md`
- **Doc type:** how-to (from frontmatter `doc_type: how-to`; matches the page, which walks one task to one goal)
- **Template used:** `formats/how_to_format.md`, plus `formats/writing_style.md`
- **Feature and goal:** Configure a Redis Database (GOAL: Expect to see updated database settings saved)
- **Format check:** fail

## Content list (Check 1)

| # | Instruction or statement | Label | Heading it sits under |
|---|---|---|---|
| 1 | "Update database settings for a Redis Capsule on the Config tab. When you finish, your saved settings are visible on the capsule." | description (not a step) | Title and description |
| 2 | Card: "Create an account" (Code Capsules account) | prerequisite | Prerequisites |
| 3 | Card: "A Space" | prerequisite | Prerequisites |
| 4 | Card: "Redis Capsule" | prerequisite | Prerequisites |
| 5 | "In your Space, open the Redis Capsule and click the Config tab." | goal | Configure your Redis database, step 1 |
| 6 | "On Config, click Edit, change the settings you need, and click Save." | goal | Configure your Redis database, step 2 |
| 7 | "Return to Config. The updated database settings you saved are shown." | goal (last step, reader sees goal) | Configure your Redis database, step 3 |
| 8 | "Changes did not save": refresh the Capsule page, confirm Save on the correct section, rebuild or redeploy note | troubleshooting (allowed here) | Troubleshooting |

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content | yes | pass | Steps 1 to 3 are all goal steps inside `## Configure your Redis database`. Prerequisites are outside Steps. Step 3 ends with the reader seeing the saved settings, matching the goal. |
| Check 2: Prerequisites | yes | pass | Account, Space, and Redis Capsule are all in `## Prerequisites` as links. None is explained on the page. Shared pages exist (see Check 3). |
| Check 3: Links | yes | pass | `/docs/shared/create-an-account`, `/docs/shared/create-a-space`, `/docs/shared/create-a-redis-capsule` all exist in `docs/shared/`. No images. No live-site links. |
| Check 4: Format and style | yes (`how_to_format.md`, `writing_style.md`) | fail | R34 fails. See checklist. |

### Check 4 checklist

Rules are taken only from `how_to_format.md` and `writing_style.md`. Line numbers are the template or style line.

| Rule | Source line | Result | Decision text |
|---|---|---|---|
| R1: Don't add custom components, CSS, inline `style` props, or other files | how_to 7 | pass | No custom components, no `style` prop. |
| R2: Sections in order, no others: Title and description, `## Prerequisites`, `## <Verb> your <Thing>`, `## Troubleshooting` | how_to 37 | pass | Heading order matches the section table. |
| R3: No Goal, Screenshots, Setup, Next steps, or Video guides sections | how_to 46 | pass | Text absent. |
| R4: `import DocCardList` directly after frontmatter | how_to 65 | pass | Line 11. |
| R5: One `#` title | how_to 66 | pass | Line 13, `# Configure Your Redis Database`. |
| R6: Sentences under title repeat the description and match the goal | how_to 67 | pass | Line 15 matches the frontmatter description and the goal. |
| R7: Nothing between title and `## Prerequisites` except the repeated sentence | how_to 68 | pass | Only line 15 sits there. |
| R8: Prerequisites are one `<DocCardList>` with one item per prerequisite | how_to 73 | pass | One DocCardList, three items. |
| R9: Item `type` is `'link'` | how_to 74 | pass | All three items. |
| R10: `href` is `/docs/shared/<page>`, never the live site | how_to 75 | pass | Lines 21 to 23. |
| R11: `label` is one emoji then two to four words | how_to 76 | pass | "Code Capsules account" (3), "A Space" (2), "Redis Capsule" (2). |
| R12: `description` is one line | how_to 77 | pass | Each is one line. |
| R13: Same emoji for same prerequisite as the writing_style table | how_to 78 | pass | 👤 account, 📦 workspace, 🛠️ how-to guide. |
| R14: Don't explain a prerequisite on the guide page | how_to 79 | pass | Text absent. |
| R15: Steps heading is `## <Verb> your <Thing>` | how_to 84 | pass | `## Configure your Redis database`. |
| R16: Steps are one numbered list directly under the heading | how_to 85 | pass | Lines 29 to 39. |
| R17: Each step has a bold imperative title on its first line; no "Step N:" | how_to 86 | pass | "Open Config", "Edit the database settings", "Confirm the saved settings". |
| R18: Step description is one to three short sentences (or a bulleted list) | how_to 87 | pass | Sentence counts: 1, 1, 2. |
| R19: Steps contain only actions needed to reach the goal | how_to 88 | pass | All three steps are needed to reach the goal. |
| R20: One action or one screen per step; name a visible screen in bold | how_to 89 | pass | Step 1 lands on the Config tab, and **Config** is bold. Doubtful; passed under the subjective rule. |
| R21: Steps contain no images, tips, or admonitions | how_to 90 | pass | Text absent. |
| R22: Last step ends with the reader seeing the goal | how_to 91 | pass | Line 39: "The updated database settings you saved are shown." |
| R23: Troubleshooting has at least one entry | how_to 95 | pass | One entry. |
| R24: Each entry is one `<details>` block | how_to 96 | pass | Lines 43 to 48. |
| R25: `<summary>` is one line, the symptom | how_to 97 | pass | "Changes did not save". |
| R26: Body is one or two sentences | how_to 98 | pass | Two sentences. The Troubleshooting decision test checks count only, so the order of cause and fix is not judged. |
| R27: Blank line after `<summary>` and before `</details>` | how_to 99 | pass | Lines 45 and 47. |
| R28: Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift` | writing_style 13 | pass | All present. Values not judged. |
| R29: One `#` title, with one or two sentences under it repeating the description | writing_style 14 | pass | Line 15 matches the description. |
| R30: Pages with cards import `DocCardList` between frontmatter and title | writing_style 15 | pass | Line 11. |
| R31: Shared prerequisite pages are linked, never repeated | writing_style 16 | pass | Links only. |
| R32: Address the reader as "you"; steps are imperative | writing_style 19 | pass | Steps 1 to 3 are imperative. |
| R33: Short sentences; no "simply," "just," or "easy" | writing_style 20 | pass | Text absent. |
| R34: UI labels are in bold, exactly as on screen | writing_style 21 | **fail** | Line 15: "...for a Redis Capsule on the **Config** tab" is not bolded. The UI label **Config** is bold in steps 1 to 3 but not in the intro sentence. |
| R35: Values the reader types or selects are in code format | writing_style 22 | pass | Text absent. |
| R36: Name UI controls by what they say or do | writing_style 23 | pass | "click **Edit**", "click **Save**". |
| R37: Don't name UI frameworks | writing_style 24 | pass | Text absent. |
| R38: Card title two to five words; description one line | writing_style 30 | pass | See R11 and R12. |
| R39: Card emoji from the writing_style table | writing_style 31 | pass | See R13. |
| R40: A card needs a link | writing_style 45 | pass | All three cards link. |
| R41: Steps use a bold title alone on the first line, a blank line, then an indented description | writing_style 46 | pass | Lines 29 to 39. |
| R42: Troubleshooting entries are plain `<details>` blocks with no `style` prop | writing_style 53 | pass | Lines 43 to 48. |
| R43: Internal links use the docs path | writing_style 65 | pass | `/docs/shared/...` |
| R44: Link text never says "here" | writing_style 66 | pass | Text absent. |
| R45: No screenshots or other images | writing_style 67 | pass | None. |

Title note (not a finding): frontmatter `title` is "How to Configure a Redis Database" and the H1 is "Configure Your Redis Database". The template uses the `<Title>` placeholder in both places, but no rule says they must match, and frontmatter values are not judged. Passed under the subjective rule.

## Tickets

### configure-1
- **Type:** Format fix
- **Title:** Bold the Config tab name in the intro sentence
- **Problem:** Line 15 (under `# Configure Your Redis Database`) reads "Update database settings for a Redis Capsule on the Config tab. When you finish, your saved settings are visible on the capsule." The UI label "Config" is not bold.
- **Rule:** `writing_style.md`, Words: "Put UI labels in bold, exactly as they appear on screen" (R34).
- **Change:**
  - On line 15, change "on the Config tab" to "on the **Config** tab". Keep the rest of the sentence unchanged.
  - Leave the frontmatter `description` as it is. It is YAML, not body text.
- **Done when:** Line 15 of `docs/products/database-capsule/redis/configure.md` shows **Config** in bold, and the rest of the sentence is unchanged.

## Proposed outline

- **Title and description**
  - `# Configure Your Redis Database`
  - One sentence repeating the description, with **Config** bold.
- **## Prerequisites**
  - One DocCardList: Code Capsules account, A Space, Redis Capsule. No change.
- **## Configure your Redis database**
  1. **Open Config**: open the Redis Capsule in your Space and click the **Config** tab.
  2. **Edit the database settings**: on **Config**, click **Edit**, change the settings, and click **Save**.
  3. **Confirm the saved settings**: return to **Config**. The updated database settings you saved are shown.
- **## Troubleshooting**
  - `<details>` "Changes did not save", with the existing body. No change.
