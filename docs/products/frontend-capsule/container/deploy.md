---
slug: "/products/frontend-capsule/container/deploy"
title: "How to Deploy a Container Frontend"
description: >-
  Deploy a static site or SPA on Code Capsules with Container hosting. When you finish, the first build is in progress on the Deploy tab Builds section.
sidebar_label: Deploy
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Host Your Frontend With Container Hosting

Deploy a static site or SPA on Code Capsules with Container hosting. When you finish, the first build is in progress on the **Deploy** tab **Builds** section.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/fork-a-demo-repo', label: '🍴 Fork demo-html', description: 'Fork codecapsules-io/demo-html on GitHub.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/configure-git-for-code-capsules', label: '🔌 GitHub connected', description: 'Link GitHub so repos appear in the wizard.'},
  ]}
/>

## Deploy your container frontend site

1. **Open the capsule wizard**

   Open your Space. Select **New Capsule**.

2. **Choose capsule details**

   On **Capsule Details**, choose **Frontend Capsule**, your Team, and Space. Click **Next**.

3. **Choose container hosting**

   On **Hosting**, select **Container**. Click **Next**.

4. **Choose a plan**

   On **Plan**, select a plan or **Custom** CPU, memory, and replicas. Click **Next**.

5. **Connect the repository**

   On **Configure**, select the **Git Repository** `codecapsules-io/demo-html` and the branch `main`. Leave **Repo subpath** empty. Click **Next**.

6. **Set build settings**

   On **Deploy**, leave **Build Command** empty, set **Path to static content** to `/`, and enter `my-container-site` as the **Capsule Name**. Click **Build & Deploy**.

7. **Check the build**

   On **Builds**, confirm the first build is queued or in progress.

## Troubleshooting

<details>
<summary>The page is blank after a successful build</summary>

Confirm **Path to static content** matches the build output folder.

</details>

<details>
<summary>The Git Repository dropdown is empty</summary>

GitHub isn't connected, or the fork isn't among the repositories you granted access to. Connect GitHub again and grant access to the fork, as described in [Configure Git for Code Capsules](/docs/shared/configure-git-for-code-capsules).

</details>