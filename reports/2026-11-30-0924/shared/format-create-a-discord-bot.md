# Format report: create-a-discord-bot

- **Run:** 2026-11-30-0924
- **Doc file:** `docs/shared/create-a-discord-bot.md`
- **Doc type:** How-to guide (frontmatter `doc_type: how-to`, matches the page)
- **Template:** `formats/how_to_format.md` (with `formats/writing_style.md`)
- **Feature:** Create a Discord Bot (from the doc's title; this docs site has no `DOCUMENTED_FEATURES.md` entry, so that setup step was skipped)
- **Goal:** Create a Discord bot, copy its token, and invite it to your server. (from the doc's `description`)
- **Format check: pass**

The doc breaks no rule marked **must** and passes every check. It breaks two rules not marked **must** in `how_to_format.md`, recorded in one Format fix ticket below.

## Content list

1. Link to Discord account page (card "🛠️ A Discord account"). `prerequisite`. Under `## Prerequisites`.
2. Link to Discord server page (card "🛠️ A Discord server"). `prerequisite`. Under `## Prerequisites`.
3. Open the Discord Developer Portal; on **Applications**, click **New Application**, enter `Echobot`, accept the terms, click **Create**. `goal`. Under `## Create your Discord bot`, step 1.
4. On the **Bot** tab, turn on **Message Content Intent** and click **Save Changes**. `goal`. Under `## Create your Discord bot`, step 2.
5. On the **Bot** tab, click **Reset Token**, confirm, and copy the token. `goal`. Under `## Create your Discord bot`, step 3.
6. On the **OAuth2** tab, under **OAuth2 URL Generator**, select the `bot` scope; under **Bot Permissions**, select **Send Messages** and **Read Message History**. `goal`. Under `## Create your Discord bot`, step 4.
7. Open the **Generated URL**, choose your server, click **Authorize**; `Echobot` appears in the server's member list. `goal` (end state). Under `## Create your Discord bot`, step 4.
8. Troubleshooting: "The bot can't read message text": enable **Message Content Intent** on the **Bot** tab, then restart the capsule. Troubleshooting entry. Under `## Troubleshooting`.

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is present and the page takes the reader through one task to one goal. |
| Check 1: Content (goal steps) | pass | Every `goal` instruction is in the steps, no `prerequisite` or `remove` content is in them, and the last step ends with `Echobot` in the server's member list. The intro matches the goal. |
| Check 2: Prerequisites | pass | Both prerequisites are cards linking to existing shared pages (`/docs/shared/create-a-discord-account`, `/docs/shared/create-a-discord-server`). Neither is explained on the page. |
| Check 3: Links | pass | Both internal links resolve to pages in `docs/shared/` by slug. No images. The Discord Developer Portal link is a third-party site, not the live product site. |
| Check 4: Format and style | pass | Sections, headings, steps list, and troubleshooting block follow the template, and no **must** rule is broken. Two other template rules are broken (prerequisite emoji, step 4 length and scope): see ticket `create-a-discord-bot-1`. |

## Tickets

### create-a-discord-bot-1

- **Type:** Format fix
- **Title:** Fix the account card emoji and split step 4.
- **Problem:**
  - Under `## Prerequisites`, the account card is labelled `'🛠️ A Discord account'`. 🛠️ is the emoji for a How-to guide; the emoji table gives 👤 for creating an account.
  - Under `## Create your Discord bot`, step 4 **Invite the bot** has four sentences and covers two screens: the **OAuth2** tab in the Developer Portal ("On the **OAuth2** tab, under **OAuth2 URL Generator**, select the `bot` scope. Under **Bot Permissions**, select ...") and the authorization page opened from the generated URL ("Open the **Generated URL** in your browser, choose your server, and click **Authorize**.").
- **Rule:**
  - `how_to_format.md`, Prerequisites: "Use the same emoji for the same prerequisite in every guide, chosen from the emoji table in `writing_style.md`." (`writing_style.md` table: 👤 = Create an account.)
  - `how_to_format.md`, Steps: "A description under it ... one to three short sentences" and "Each step is one action or one screen."
- **Change:**
  - [ ] Change the account card label from `'🛠️ A Discord account'` to `'👤 A Discord account'`.
  - [ ] Split step 4 into two steps:
    - 4. **Generate the invite URL**: On the **OAuth2** tab, under **OAuth2 URL Generator**, select the `bot` scope. Under **Bot Permissions**, select **Send Messages** and **Read Message History**, then copy the **Generated URL**.
    - 5. **Authorize the bot**: Open the generated URL in your browser, choose your server, and click **Authorize**. `Echobot` appears in your server's member list.
- **Done when:** the account card's label starts with 👤, and the steps list has five steps, each with one to three sentences on one screen, with the last ending "`Echobot` appears in your server's member list."
