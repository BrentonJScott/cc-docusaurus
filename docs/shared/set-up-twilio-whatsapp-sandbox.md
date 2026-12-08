---
doc_type: how-to
slug: "/shared/set-up-twilio-whatsapp-sandbox"
title: "How to set up a Twilio WhatsApp sandbox"
relates_to:
  - repo: TODO
    paths:
      - TODO
description: >-
  Create a Twilio account and join its WhatsApp sandbox from your phone so you can test a WhatsApp bot.
sidebar_label: "Twilio WhatsApp Sandbox"
doc_version: drift
---

import DocCardList from '@theme/DocCardList';

# How to set up a Twilio WhatsApp sandbox

Create a Twilio account and join its WhatsApp sandbox from your phone so you can test a WhatsApp bot.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: 'https://www.twilio.com/try-twilio', label: '💻 A Twilio account', description: 'Sign up for Twilio to use its WhatsApp sandbox.'},
  ]}
/>

You also need WhatsApp installed on your phone.

## Steps

1. **Sign in to Twilio**

   Sign in to Twilio.

2. **Open the WhatsApp sandbox**

   Open the WhatsApp sandbox page in the console at `https://www.twilio.com/console/sms/whatsapp/sandbox`.

3. **Find the join code**

   Under **Sandbox Participants**, find the sandbox WhatsApp number and the join code that starts with `join`.

4. **Join the sandbox**

   Send the join code from your phone to that number. Twilio replies to confirm you've joined the sandbox.

## Troubleshooting

<details>
<summary>Twilio doesn't reply to the join code</summary>

The code was sent to the wrong number or with a typo. Copy the code exactly from Sandbox Participants and send it to the sandbox number shown there.

</details>
