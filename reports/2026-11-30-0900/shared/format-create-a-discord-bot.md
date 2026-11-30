# Format report: create-a-discord-bot

- Run: 2026-11-30-0900
- Doc: docs/shared/create-a-discord-bot.md
- Doc type: How-to guide (`doc_type: how-to`, matches page)
- Template: formats/how_to_format.md
- Feature/goal: shared page. Goal from description: create a Discord bot, copy its token, and invite it to your server.
- Format check: fail

## Content list
1. Have a Discord account - prerequisite - Prerequisites (card, link exists)
2. Create the application `Echobot` in the Developer Portal - goal - Create your Discord bot
3. Enable Message Content Intent - goal - Create your Discord bot
4. Reset and copy the token - goal - Create your Discord bot
5. Generate the invite URL, authorize it for "your server" - goal - Create your Discord bot
6. (Implicit) have a Discord server to invite the bot to - prerequisite - not listed anywhere; step 4 says "choose your server"
7. Troubleshooting: bot can't read message text - n/a - Troubleshooting

## Check results
| Check | Status | Reason |
|---|---|---|
| Step 1 doc type | pass | matches |
| Check 1: Content | pass | steps reach the goal; step 4 ends with Echobot in the member list |
| Check 2: Prerequisites | fail | a Discord server is needed (step 4 "choose your server") but is not listed |
| Check 3: Links | pass | create-a-discord-account exists; no broken links |
| Check 4: Format and style | pass | sections, card list and troubleshooting match template |

## Tickets
### create-a-discord-bot-1
- **Type**: Move to prerequisites
- **Title**: Add a Discord server to Prerequisites
- **Problem**: Step 4 "Invite the bot" says "choose your server" but `## Prerequisites` only lists a Discord account. The reader needs an existing server they can add bots to.
- **Rule**: FORMAT.MD Check 2: every prerequisite must be in `## Prerequisites` and linked.
- **Change**: [ ] Add a card for a Discord server linking to a new shared page. [ ] Raise the shared page ticket below.
- **Done when**: Prerequisites has a linked card for a Discord server and the target page exists.

### shared-create-a-discord-server
- **Type**: Shared page
- **Title**: Create a shared page for creating a Discord server
- **Problem**: No page exists in `docs/shared/` for creating a Discord server (grep of `reports/` found no existing ticket).
- **Rule**: FORMAT.MD Check 2, Shared page ticket.
- **Change**: Create `docs/shared/create-a-discord-server.md`, slug `/shared/create-a-discord-server`, How-to guide with `doc_type: how-to`. Outline: Prerequisite card for `create-a-discord-account`; steps: click **+ Add a Server**, choose **Create My Own**, choose the server's purpose, name it, click **Create**; last step: the new server appears in the server list. Troubleshooting: the **+** button is missing.
- **Done when**: the page exists and passes the format check.

## Proposed outline
- Title and description
- Prerequisites: cards for Discord account and Discord server
- Create your Discord bot: 1 Create the application; 2 Enable Message Content Intent; 3 Copy the token; 4 Invite the bot
- Troubleshooting: bot can't read message text
