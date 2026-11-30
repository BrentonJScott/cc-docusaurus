---
slug: "/products/frontend-capsule/static/deploy"
title: "Deploy a Static Frontend"
description: >-
  Deploy a Next.js static export to a Frontend Capsule with static hosting. When you finish, the first build is in progress on the Deploy tab Builds section.
sidebar_label: "Deploy a Static Frontend"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Deploy a Static Frontend

Deploy a Next.js static export to a Frontend Capsule with static hosting. When you finish, the first build is in progress on the **Deploy** tab **Builds** section.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/frontend/next.js', label: '🛠️ A Next.js app', description: 'Follow the guide to set up your Next.js app.'},
    {type: 'link', href: '/docs/shared/configure-git-for-code-capsules', label: '🔌 GitHub connected', description: 'Link GitHub so your repository appears in the wizard.'},
  ]}
/>

## Deploy your static frontend

1. **Open the capsule wizard**

   Open the Space for this app. Click **+** and select **New Capsule**.

2. **Choose capsule details**

   On **Capsule Details**, choose **Frontend Capsule**, your Team, and your Space. Click **Next**.

3. **Choose static hosting**

   On **Hosting**, select **Static**. Click **Next**.

4. **Choose a plan**

   On **Plan**, select **Free**. Click **Next**.

5. **Connect the repository**

   On **Configure**, select the **Git Repository** that holds your app and the branch to deploy. Click **Next**.

6. **Set build settings**

   In your `next.config` file, set `output: 'export'`. On **Deploy**, set **Build Command** to `npm run build` and **Path to static content** to `out`. Click **Build & Deploy**.

7. **Check the build**

   On the capsule **Deploy** tab, open **Builds**. The first build is in progress or queued.

## Troubleshooting

<details>
<summary>The build fails because the out folder is missing</summary>

The export is not turned on, so Next.js does not write the `out` folder. Set `output: 'export'` in `next.config`, then click **Build & Deploy** again.

</details>

<details>
<summary>The Git Repository dropdown is empty</summary>

GitHub is not connected, or the repository was not included in the access grant. Follow [Configure Git for Code Capsules](/docs/shared/configure-git-for-code-capsules) and confirm your repository is listed.

</details>
