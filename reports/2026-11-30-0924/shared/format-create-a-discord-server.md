# Format report: create-a-discord-server

- Run: 2026-11-30-0924
- Doc: `docs/shared/create-a-discord-server.md`
- Doc type: How-to guide (from frontmatter `doc_type: how-to`, which matches what the page does)
- Template: `formats/how_to_format.md`
- Feature: Create a Discord Server (from the doc's title; this docs site has no `DOCUMENTED_FEATURES.md` entry for its docs)
- Goal: Create a Discord server so you have somewhere to add your bot (from the doc's `description`)
- Format check: pass

## Content list

| # | Instruction or statement | Label | Current heading |
|---|---|---|---|
| 1 | "Create a Discord server so you have somewhere to add your bot." | goal (description) | Title and description |
| 2 | Card: "A Discord account", "Sign up for Discord to own the server." | prerequisite | `## Prerequisites` |
| 3 | "In Discord, click **+ Add a Server**." | goal | `## Create your Discord server` |
| 4 | "Choose **Create My Own**." | goal | `## Create your Discord server` |
| 5 | "Choose the server's purpose." | goal | `## Create your Discord server` |
| 6 | "Enter a name for the server and click **Create**. The new server appears in your server list." | goal (ends with the goal reached) | `## Create your Discord server` |
| 7 | "The + Add a Server button is missing": "You aren't signed in to the Discord app. Sign in, then look for the **+** at the bottom of the server list." | troubleshooting | `## Troubleshooting` |

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is present and the page walks through one task to one goal. |
| Check 1: Content | pass | Every goal instruction is in the steps; no prerequisite or removable content in the steps; the last step ends with "The new server appears in your server list."; the description matches the goal. |
| Check 2: Prerequisites | pass | The one prerequisite (a Discord account) is a card linking to the shared page `/docs/shared/create-a-discord-account`, which exists. |
| Check 3: Links | pass | `/docs/shared/create-a-discord-account` matches the slug of `docs/shared/create-a-discord-account.md`. No images. No links to the live product site. |
| Check 4: Format and style | pass | Sections, headings, steps, and troubleshooting follow every **must** rule. One non-**must** rule is broken: the prerequisite card's emoji (see ticket `create-a-discord-server-1`). |

## Tickets

### create-a-discord-server-1
- **Type:** Format fix
- **Title:** Use the account emoji on the Discord account card.
- **Problem:** Under `## Prerequisites`, the card for the account prerequisite uses the How-to guide emoji: `label: '🛠️ A Discord account'`.
- **Rule:** `how_to_format.md`, Prerequisites: "Use the same emoji for the same prerequisite in every guide, chosen from the emoji table in `writing_style.md`." The `writing_style.md` emoji table maps 👤 to "Create an account".
- **Change:**
  - [ ] Change the card label from `'🛠️ A Discord account'` to `'👤 A Discord account'`.
- **Done when:** The prerequisite card in `docs/shared/create-a-discord-server.md` reads `label: '👤 A Discord account'`.

## Proposed outline

Not required: the doc passes the format check.
