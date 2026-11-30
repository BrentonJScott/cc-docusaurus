---
slug: "/shared/create-a-discord-bot"
title: "How to Create a Discord Bot"
description: >-
  Create a Discord bot, copy its token, and invite it to your server.
sidebar_label: "Create a Discord Bot"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Create a Discord Bot

Create a Discord bot, copy its token, and invite it to your server.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-a-discord-account', label: '👤 A Discord account', description: 'Sign up for Discord to own the bot.'},
    {type: 'link', href: '/docs/shared/create-a-discord-server', label: '🛠️ A Discord server', description: 'Create a server to add the bot to.'},
  ]}
/>

## Create your Discord bot

1. **Create the application**

   Open the [Discord Developer Portal](https://discord.com/developers/applications). On **Applications**, click **New Application**, enter the name `Echobot`, accept the terms, and click **Create**.

2. **Enable Message Content Intent**

   On the **Bot** tab, turn on **Message Content Intent** and click **Save Changes**.

3. **Copy the token**

   On the **Bot** tab, click **Reset Token**, confirm, and copy the token. Keep it for your capsule.

4. **Invite the bot**

   On the **OAuth2** tab, under **OAuth2 URL Generator**, select the `bot` scope and, under **Bot Permissions**, select **Send Messages** and **Read Message History**. Open the **Generated URL** in your browser, choose your server, and click **Authorize**. `Echobot` appears in your server's member list.

## Troubleshooting

<details>
<summary>The bot can't read message text</summary>

**Message Content Intent** is off. Enable it on the **Bot** tab, then restart the capsule.

</details>
