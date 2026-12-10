---
doc_type: how-to
slug: "/backend/node.js/node.js-discord-bot"
title: "How to host a Node.js Discord bot"
relates_to:
  - repo: codecapsules-io/nodejs-discord-echobot
    paths:
      - TODO
description: >-
  Deploy the Node.js Discord echo bot to a Backend Capsule and see it reply in Discord.
sidebar_label: "Node.js Discord Bot"
doc_version: drift
---

# How to host a Node.js Discord bot

Deploy the Node.js Discord echo bot to a Backend Capsule and see it reply in Discord.

## Prerequisites

- 👤 Code Capsules account. Sign up and open your Personal Team.
- 🍴 Fork `nodejs-discord-echobot`. Fork `codecapsules-io/nodejs-discord-echobot` to your GitHub account.
- 📦 A Space. Create a Space to deploy into.
- 🔌 GitHub connected. Give Code Capsules access to your `nodejs-discord-echobot` fork.
- 🤖 A Discord bot. Create a bot, copy its token, and add it to your server.

## Steps

1. **Start a Backend Capsule**

   In your Space, select **+** to add a new capsule.

2. **Choose the capsule type**

   Choose **Backend** on **Capsule Details**.

3. **Choose your Team**

   Choose your Team.

4. **Choose your Space**

   Choose your Space.

5. **Select Next**

   Select **Next**.

6. **Choose the plan**

   On **Plan**, choose **Basic**.

7. **Select Next**

   Select **Next**.

8. **Connect the repository**

   On **Source Code**, choose your `nodejs-discord-echobot` fork as the **Git Repository**.

9. **Choose the branch**

   Choose `main` as the **Branch**.

10. **Select Next**

    Select **Next**.

11. **Set the run command**

   On **Build and Deploy Settings**, leave **Run Command** blank.

12. **Create the capsule**

   Select **Create Capsule**.

13. **Check the first build**

   Open the **Builds** tab. Wait for the first build to finish.

14. **Add the bot token**

   On the **Config** tab, under **Environment Variables**, add `TOKEN` with your Discord bot's token as the value.

15. **Save the token**

   Select **Save**.

16. **Turn the capsule off**

    Turn the capsule's toggle off.

17. **Turn the capsule on**

    Turn the capsule's toggle on. Wait for it to start.

18. **Chat with the bot**

    In your Discord server, send a message in any channel the bot can see. The bot replies with the same message.

## Troubleshooting

<details>
<summary>The Repository dropdown doesn't list `nodejs-discord-echobot`</summary>

Code Capsules doesn't have access to your fork. Add the repository to the Code Capsules GitHub app, then reopen the capsule wizard.

</details>

<details>
<summary>The bot is online but doesn't reply to messages</summary>

The bot can't read message text. In the Discord Developer Portal, enable **Message Content Intent** on the **Bot** tab, then restart the capsule.

</details>

<details>
<summary>The bot stays offline in the member list</summary>

The `TOKEN` value is wrong or was reset. Copy a new token from the **Bot** tab, update `TOKEN` on the **Config** tab, and restart the capsule.

</details>
