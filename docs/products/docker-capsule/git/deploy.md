---
slug: "/products/docker-capsule/git/deploy"
title: "How to Deploy a Dockerfile From Git"
description: >-
  Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the first build is running on the Deploy tab Builds section.
sidebar_label: Deploy
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Host Your Dockerfile From Git

Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the first build is running on the Deploy tab Builds section.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/configure-git-for-code-capsules', label: '🔌 GitHub connected', description: 'Link GitHub so repos appear in the wizard.'},
  ]}
/>

## Deploy your Docker capsule from Git

1. **Open the capsule wizard**

   Open your Space. Click **+** and select **New Capsule**.

2. **Choose Docker Capsule**

   On **Capsule Details**, select **Docker Capsule**, your Team, and Space. Click **Next**.

3. **Choose plan**

   On **Plan**, select a plan. Click **Next**.

4. **Select Git source**

   On **Source**, select **Git repository**, **Git Repository**, and **Branch**. Click **Next**.

5. **Set build paths**

   On **Deploy**, set **Dockerfile location** to `/Dockerfile` and **Docker build context** to `/`, then enter a **Capsule Name**, such as `my-docker-app`.

6. **Create the capsule**

   Click **Create Capsule**. Code Capsules links the repo and assigns a hostname.

7. **Confirm the first build**

   Open the **Builds** section of the **Deploy** tab. The first build for the new capsule is in progress.

## Troubleshooting

<details>
<summary>The build fails immediately</summary>

Open **Builds** and read the log. Confirm the Dockerfile path and container requirements.

</details>

<details>
<summary>The Git Repository dropdown is empty</summary>

GitHub isn't connected, or your repository isn't among those you granted access to. Connect GitHub again and grant access to the repository.

</details>