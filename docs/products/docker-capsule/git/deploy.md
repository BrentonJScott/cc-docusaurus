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

# Deploy Your Dockerfile From a Git Repository

Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the first build is running on the Deploy tab Builds section.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/configure-git-for-code-capsules', label: '🔌 GitHub connected', description: 'Link GitHub so repos appear in the wizard.'},
    {type: 'link', href: '/docs/shared/container-requirements', label: '📋 Container requirements', description: 'Port, 0.0.0.0, and CMD.'},
  ]}
/>

## Deploy your Docker capsule from Git

1. **Open the capsule wizard**

   Open your Space. Click **+** and select **New Capsule**.

2. **Choose Docker Capsule**

   Select **Docker Capsule**, your Team, and Space. Click **Next**.

3. **Choose plan**

   On **Plan**, select a plan. Click **Next**.

4. **Select Git source**

   On **Source**, select **Git repository**, **Git Repository**, and **Branch**. Click **Next**.

5. **Set build paths**

   On **Deploy**, set **Dockerfile location** and **Docker build context** if the Dockerfile is not at the repository root, then enter **Capsule Name**.

6. **Create and build**

   Click **Create Capsule**. Code Capsules links the repo, assigns a hostname, and starts the first build on **Builds**.

## Troubleshooting

<details>
<summary>The build fails immediately</summary>

Open **Builds** and read the log. Confirm the Dockerfile path and [container requirements](/docs/products/docker-capsule/container-requirements/).

</details>

<details>
<summary>Changes did not save</summary>

Refresh the Capsule page and confirm you clicked **Save** on the correct section.

</details>