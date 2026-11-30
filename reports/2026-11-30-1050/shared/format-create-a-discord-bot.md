# Format report: docs/shared/create-a-discord-bot.md

- Run timestamp: 2026-11-30-1050
- Doc file: docs/shared/create-a-discord-bot.md
- Doc type: how-to (frontmatter `doc_type: how-to` matches the page; Step 1 passes)
- Template used: formats/how_to_format.md (plus formats/writing_style.md)
- Feature: Create a Discord Bot (no DOCUMENTED_FEATURES.MD entry; taken from the doc title)
- Goal: Create a Discord bot, copy its token, and invite it to your server. (taken from the description)
- Format check: fail

## Content list (Check 1)

Under title/description:
1. goal: "Create a Discord bot, copy its token, and invite it to your server." (intro line)

Under `## Prerequisites`:
2. prerequisite: card "A Discord account" (links to /docs/shared/create-a-discord-account)
3. prerequisite: card "A Discord server" (links to /docs/shared/create-a-discord-server)

Under `## Create your Discord bot`:
4. goal: Step 1 **Create the application**: open the Discord Developer Portal, click **New Application**, enter `Echobot`, accept the terms, click **Create**.
5. goal: Step 2 **Enable Message Content Intent**: on the **Bot** tab, turn on **Message Content Intent** and click **Save Changes**.
6. goal: Step 3 **Copy the token**: on the **Bot** tab, click **Reset Token**, confirm, and copy the token.
7. goal: Step 3, second sentence: "Keep it for your capsule."
8. goal: Step 4 **Invite the bot**: on the **OAuth2** tab, select the `bot` scope; select **Send Messages** and **Read Message History**; open the **Generated URL**, choose your server, and click **Authorize**.
9. goal: Step 4, last sentence (end state): "`Echobot` appears in your server's member list."

Under `## Troubleshooting`: one `<details>` entry ("The bot can't read message text"). Troubleshooting is not labelled in Check 1.

Check 1 result: every goal instruction is inside `## Create your Discord bot`, both prerequisites are in `## Prerequisites`, nothing is labelled `remove`, and the last step states what the reader sees. Pass.

## Checklist (Check 4)

Rules are taken from how_to_format.md and writing_style.md. Each line gives the decisive doc text.

- R1 (how_to, Built-in pieces): no custom components, CSS, inline `style` props, or other files. pass. Only DocCardList and plain `<details>` are used.
- R2 (how_to, Sections): sections are Prerequisites, `## Create your Discord bot`, Troubleshooting, in that order, with no others. pass.
- R3 (how_to, Sections row 1): frontmatter, DocCardList import, one `#` title, one or two sentences. pass.
- R4 (how_to, Sections): no Goal, Screenshots, Setup, Next steps, or Video sections. pass. None present.
- R5 (how_to, Title and description): DocCardList import directly after frontmatter. pass. `import DocCardList from '@theme/DocCardList';`
- R6 (how_to, Title and description): one `#` title. pass. `# Create a Discord Bot`
- R7 (how_to, Title and description): one or two sentences under the title repeat the description and match the goal. pass. "Create a Discord bot, copy its token, and invite it to your server."
- R8 (how_to, Title and description): nothing between title and `## Prerequisites`. pass.
- R9 (how_to, Prerequisites): one `<DocCardList>` with one item per prerequisite. pass. One list with two items.
- R10 (how_to, Prerequisites): `type` is always `'link'`. pass.
- R11 (how_to, Prerequisites): `href` is a `/docs/shared/<page>` link, never the live product site. pass. `/docs/shared/create-a-discord-account`, `/docs/shared/create-a-discord-server`.
- R12 (how_to, Prerequisites; writing_style, Page pieces): label is one emoji then two to four words, and the emoji is from the table. pass for the word count and the emoji being in the table (`🛠️ A Discord server`: three words). Account card: see R14.
- R13 (how_to, Prerequisites; writing_style, Page pieces): card description is one line. pass.
- R14 (how_to, Prerequisites: "Use the same emoji for the same prerequisite in every guide, chosen from the emoji table"; writing_style, Page pieces emoji table): fail. Text: `label: '🛠️ A Discord account'`. The table maps 👤 to "Create an account", and the card links to `/docs/shared/create-a-discord-account`. The other guides that link an account-creation page use 👤 (for example docs/products/alerting.md: `label: '👤 Code Capsules account'`, linking /docs/shared/create-an-account). 🛠️ is the table's "How-to guide" icon.
- R15 (how_to, Prerequisites): prerequisites are not explained on the guide page. pass.
- R16 (how_to, Steps): heading is `## <Verb> your <Thing>`. pass. `## Create your Discord bot`.
- R17 (how_to, Steps): steps are one numbered list directly under the heading. pass.
- R18 (how_to, Steps; writing_style, Page pieces): each item has a bold imperative title alone on its first line, and no "Step N:". pass. Titles: **Create the application**, **Enable Message Content Intent**, **Copy the token**, **Invite the bot**.
- R19 (how_to, Steps: "one to three short sentences, or a short bulleted list when the reader enters several values on one screen"; decision test: sentence count): fail. Step 4 description has four sentences by terminal punctuation: "...select the `bot` scope." / "Under **Bot Permissions**, select **Send Messages** and **Read Message History**." / "Open the **Generated URL** in your browser, choose your server, and click **Authorize**." / "`Echobot` appears in your server's member list." The description is prose, not a bulleted list. Steps 1-3 have one or two sentences each and pass.
- R20 (how_to, Steps): steps contain only actions needed for the goal. pass. Subjective; "Keep it for your capsule." is judged needed for the token step.
- R21 (how_to, Steps: one action or one screen; name screens in bold). pass. Subjective. Step 4 names the **OAuth2** tab and the **Generated URL** in bold.
- R22 (how_to, Steps): no images, tips, or admonitions in steps. pass.
- R23 (how_to, Steps): last step ends with the reader seeing the goal. pass. "`Echobot` appears in your server's member list."
- R24 (how_to, Troubleshooting): at least one entry. pass.
- R25 (how_to, Troubleshooting; decision test: details block): each entry is one `<details>` block with a one-line `<summary>`. pass.
- R26 (how_to, Troubleshooting): body is one or two sentences, cause then fix. pass. "**Message Content Intent** is off. Enable it on the **Bot** tab, then restart the capsule."
- R27 (how_to, Troubleshooting): blank line after `</summary>` and before `</details>`. pass.
- R28 (writing_style, Every doc): frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`. pass.
- R29 (writing_style, Every doc): one `#` title, with the description repeated under it. pass. (Same as R6 and R7.)
- R30 (writing_style, Every doc): pages with cards import DocCardList between frontmatter and title. pass.
- R31 (writing_style, Every doc): shared prerequisites are linked, and their steps are not repeated. pass.
- R32 (writing_style, Words): address the reader as "you," and write steps in the imperative. pass.
- R33 (writing_style, Words): no "simply," "just," or "easy." pass. Text absent.
- R34 (writing_style, Words): UI labels in bold, exactly as on screen. pass. **Applications** (step 1), **Message Content Intent**, **Save Changes**, **Reset Token**, **OAuth2**, **Authorize**.
- R35 (writing_style, Words): values the reader types or selects in code format. pass. `Echobot`, `bot`.
- R36 (writing_style, Words): UI controls named by what they say or do, not colour or position. pass.
- R37 (writing_style, Words): no UI framework names. pass.
- R38 (writing_style, Page pieces): cards for lists of links; a card needs a link. pass.
- R39 (writing_style, Page pieces): numbered steps; first item starts with a bold title on its own line. pass.
- R40 (writing_style, Page pieces): troubleshooting is a plain `<details>` block with no `style` prop. pass.
- R41 (writing_style, Links and images): internal links use the docs path. pass. `/docs/shared/...`
- R42 (writing_style, Links and images): link text says where the link goes, never "here." pass. Only external link is "[Discord Developer Portal]".
- R43 (writing_style, Links and images): no screenshots or images. pass.
- R44 (FORMAT.MD, Doc type frontmatter): `doc_type` is an allowed value. pass. `doc_type: how-to`.

Check 4 result: fail (R14, R19).

## Check results

| Check | Applies to how-to | Status | Reason |
|---|---|---|---|
| Check 1: Content (goal steps) | yes | pass | Goal instructions are all in `## Create your Discord bot`; no `remove` items; last step states the end result. |
| Check 2: Prerequisites | yes | pass | Two prerequisites, both in `## Prerequisites` and linked to `docs/shared/` pages that exist (`create-a-discord-account.md`, `create-a-discord-server.md`). Emoji issue is reported under Check 4. |
| Check 3: Links | yes | pass | Internal links `/docs/shared/create-a-discord-account` and `/docs/shared/create-a-discord-server` both exist. No images. The Discord Developer Portal link is external. |
| Check 4: Format and style | yes | fail | R14 (account card emoji) and R19 (Step 4 has four sentences). |

## Tickets

### create-a-discord-bot-1
- **Type:** Format fix
- **Title:** Fix the Invite the bot step length and the account card emoji in Create a Discord Bot.
- **Problem:**
  - Step 4 **Invite the bot** has four sentences in its description: "On the **OAuth2** tab, under **OAuth2 URL Generator**, select the `bot` scope." / "Under **Bot Permissions**, select **Send Messages** and **Read Message History**." / "Open the **Generated URL** in your browser, choose your server, and click **Authorize**." / "`Echobot` appears in your server's member list."
  - Prerequisite card `label: '🛠️ A Discord account'` uses the How-to guide icon for an account-creation link.
- **Rule:**
  - `how_to_format.md`, Steps: "one to three short sentences, or a short bulleted list when the reader enters several values on one screen" (R19).
  - `how_to_format.md`, Prerequisites, and `writing_style.md`, Page pieces emoji table: "Use the same emoji for the same prerequisite in every guide, chosen from the emoji table" (R14). The table maps 👤 to "Create an account".
- **Change:**
  - [ ] In the Step 4 description, keep to three sentences or fewer. Suggested text: "On the **OAuth2** tab, under **OAuth2 URL Generator**, select the `bot` scope and, under **Bot Permissions**, select **Send Messages** and **Read Message History**. Open the **Generated URL** in your browser, choose your server, and click **Authorize**. `Echobot` appears in your server's member list."
  - [ ] Change the account card label from `🛠️ A Discord account` to `👤 A Discord account`. Keep the href and description.
- **Done when:** Step 4 has three sentences or fewer by terminal punctuation, the account card label starts with 👤, and this check reports `Format check: pass` for the doc.

## Proposed outline (Check 4 failed)

- Title and description: `# Create a Discord Bot`, then the description sentence (unchanged).
- `## Prerequisites`: one DocCardList with two cards: 👤 A Discord account (`/docs/shared/create-a-discord-account`); 🛠️ A Discord server (`/docs/shared/create-a-discord-server`).
- `## Create your Discord bot`: numbered steps 1 Create the application, 2 Enable Message Content Intent, 3 Copy the token, 4 Invite the bot (three sentences or fewer).
- `## Troubleshooting`: one `<details>` entry, "The bot can't read message text" (unchanged).
