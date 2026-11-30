# Format report: docs/shared/create-a-discord-bot.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/shared/create-a-discord-bot.md`
- **Doc type:** How-to guide (decided in Step 1; no `doc_type` in frontmatter)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** DOCUMENTED_FEATURES.md not available. No `## Goal` section, so the goal is inferred from the title and description: create a Discord bot, copy its token, and invite it to a server (expect the bot in the server and its token copied).
- **Format check:** fail

## Content list

1. (Prerequisites) A Discord account: prerequisite, links to discord.com
2. (Create your Discord bot) Create the application in the Developer Portal: goal
3. (Create your Discord bot) Enable Message Content Intent on **Bot** tab: goal
4. (Create your Discord bot) Copy the bot token: goal
5. (Create your Discord bot) Invite the bot to the server: goal

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | fail | `doc_type` missing from frontmatter (Add doc type ticket). Page is a single-task How-to. |
| Check 1: Content | fail | Last step does not say what the reader sees (bot appears in the server). Invite step gives no values (OAuth2 scope `bot`, permissions, where to get the URL); application name not stated. |
| Check 2: Prerequisites | fail | The prerequisite links to `https://discord.com/register`, not a shared page. |
| Check 3: Links | fail | Prerequisite link is an external URL; how-to prerequisites must link to a page in `docs/shared/`. |
| Check 4: Format and style | fail | Prerequisite card `href` is not `/docs/shared/<page>`; emoji 💻 is not one of the standard prerequisite emoji, acceptable only for tools; steps do not start with screen name in bold. |

## Tickets

### create-a-discord-bot-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version` but no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### create-a-discord-bot-2
- **Type:** Shared page
- **Title:** Link the Discord account prerequisite to a shared page.
- **Problem:** `## Prerequisites` card: `href: 'https://discord.com/register'`.
- **Rule:** `how_to_format.md`, Prerequisites: `href` is the shared page `/docs/shared/<page>`; Check 2/3.
- **Change:** Create `docs/shared/create-a-discord-account.md` (see `shared-create-a-discord-account` below), then point the card at `/docs/shared/create-a-discord-account`.
- **Done when:** The card links to an existing shared page.

### create-a-discord-bot-3
- **Type:** Format fix
- **Title:** Make steps specific and end on the goal.
- **Problem:** Step 4 reads "Invite the bot to your Discord server." with no values, and nothing says what the reader sees at the end.
- **Rule:** `how_to_format.md`, Steps: exact values; last step ends with the reader seeing the goal.
- **Change:** - [ ] Start each step with the portal screen name in bold.
  - [ ] State the application name to use and the invite scopes/permissions to select.
  - [ ] End step 4 with what the reader sees (the bot is listed in the server's member list).
- **Done when:** Every value is stated and the last step ends with the goal visible.

### create-a-discord-bot-4
- **Type:** Shared page
- **Title:** Create shared page: create-a-discord-account (ticket ID shared-create-a-discord-account)
- **Problem:** No shared page exists for signing up for Discord (`docs/shared/` has no such file; no existing ticket in `reports/`).
- **Rule:** `FORMAT.MD`, Check 2: shared page ticket.
- **Change:** Proposed file `docs/shared/create-a-discord-account.md`, slug `/shared/create-a-discord-account`. Outline: Prerequisites none; steps 1. Open discord.com and register with email, username, password; 2. Verify the email address. Ends with the reader signed in to Discord. Troubleshooting: email not received.
- **Done when:** Page exists and passes format check.

This is ticket ID `shared-create-a-discord-account`.


## Proposed outline

- Frontmatter (add `doc_type: how-to`), import `DocCardList`
- `# Create a Discord Bot` plus description sentence
- `## Prerequisites`: card `👤`/💻 A Discord account -> `/docs/shared/create-a-discord-account`
- `## Create your Discord bot`: 1. Create the application; 2. Enable Message Content Intent; 3. Copy the token; 4. Invite the bot (exact scopes; ends with bot visible in server)
- `## Troubleshooting`: bot can't read message text
