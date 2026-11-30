# Format report: node.js-discord-bot.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/backend/node.js/node.js-discord-bot.md`
- **Doc type:** How-to guide (not declared in frontmatter)
- **Template:** `formats/how_to_format.md`
- **Feature and goal source:** the doc's intro and the earlier report `reports/2026-11-25-0828/backend/node.js/format-node.js-discord-bot.md`. Feature: Host a Node.js Discord Bot. Goal: Expect the bot to come online in Discord.
- **Format check:** fail

## Content list

1. **prerequisite** - Cards: account, fork `nodejs-discord-echobot`, Space, GitHub connected, Discord bot - `## Prerequisites`
2. **goal** - Click **+**, **New Capsule** - `## Deploy your Node.js Discord bot` (step 1)
3. **goal** - **Capsule Details**: Backend Capsule, Team, Space - step 2
4. **goal** - **Plan**: **Basic** - step 3
5. **goal** - **Source Code**: `nodejs-discord-echobot` fork, `main` - step 4
6. **goal** - **Build and Deploy Settings**: Run Command blank - step 5
7. **goal** - **Create Capsule**, wait for first build - step 6
8. **goal** - **Config** tab: add `TOKEN` env var, **Save** - step 7
9. **goal** - Restart the capsule - step 8
10. **goal** - Bot shows online in member list and echoes messages - step 9
11. Troubleshooting entries (3) - `## Troubleshooting`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | pass | All goal steps are in the steps section; last step ends with the bot online and replying. |
| Check 2: Prerequisites | pass | Five cards, each linking an existing `docs/shared/` page (`create-a-discord-bot` exists). |
| Check 3: Links | pass | All five shared targets exist. No images. |
| Check 4: Format and style | fail | The Discord bot card uses 🤖, which is not in the `writing_style.md` emoji table. |

## Tickets

### node.js-discord-bot-1

- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### node.js-discord-bot-2

- **Type:** Format fix
- **Title:** Use an emoji from the approved table on the Discord bot card.
- **Problem:** `label: '🤖 A Discord bot'` in `## Prerequisites`. 🤖 is not in the table, so the card shows a page icon.
- **Rule:** `writing_style.md`, Page pieces: "Use one from this table; any other emoji shows a page icon." `how_to_format.md`, Prerequisites: same emoji for the same prerequisite in every guide.
- **Change:** Either change the emoji to 🛠️ (the card links a shared how-to), or add a Discord bot row to the `writing_style.md` table and `custom.css` icon set and use it in both Discord guides.
- **Done when:** The card's emoji is in the approved table and matches the other Discord guide.

## Proposed outline

- Frontmatter: add `doc_type: how-to`
- `# Host Your Node.js Discord Bot` plus one-sentence description
- `## Prerequisites`: five `DocCardList` cards (account, fork, Space, GitHub, Discord bot with approved emoji)
- `## Deploy your Node.js Discord bot`: nine numbered steps as now
- `## Troubleshooting`: three `<details>` entries as now
