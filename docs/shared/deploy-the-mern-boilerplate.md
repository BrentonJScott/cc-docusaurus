---
slug: "/shared/deploy-the-mern-boilerplate"
title: "How to Deploy the MERN Boilerplate"
description: >-
  Deploy the MERN boilerplate from your fork as a Backend Capsule so you have a capsule to build on.
sidebar_label: "Deploy the MERN boilerplate"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Deploy the MERN Boilerplate

Deploy the MERN boilerplate from your fork as a Backend Capsule so you have a capsule to build on.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/fork-a-demo-repo', label: '🍴 Fork the MERN boilerplate', description: 'Fork the MERN boilerplate repository on GitHub.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/connect-github', label: '🔌 GitHub connected', description: 'Link GitHub so the fork appears in the wizard.'},
  ]}
/>

## Deploy your MERN boilerplate

1. **Open the capsule wizard**

   Open your Space. Click **+** and select **New Capsule**.

2. **Choose the capsule type, Team, and Space**

   On **Capsule Details**, choose **Backend Capsule**, your Team, and your Space. Click **Next**.

3. **Choose the plan**

   On **Plan**, choose a plan. Click **Next**.

4. **Connect the repository**

   On **Configure**, select your fork of the MERN boilerplate as the repository and choose its branch. Click **Next**.

5. **Create the capsule**

   Click **Create Capsule**.

6. **Confirm the first build**

   On the capsule **Deploy** tab, open **Builds**. The first build is in progress.

## Troubleshooting

<details>
<summary>The Repository dropdown is empty</summary>

GitHub isn't connected, or the fork isn't among the repositories you granted access to. Connect GitHub again and grant access to the fork.

</details>
