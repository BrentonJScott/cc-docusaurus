---
slug: "/products/docker-capsule/deploy"
title: "How to Deploy a Docker Capsule"
description: >-
  Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the capsule is created and its first build is running on Builds.
sidebar_label: "Deploy"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Deploy a Docker Capsule

Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the capsule is created and its first build is running on **Builds**.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/configure-git-for-code-capsules', label: '🔌 GitHub connected', description: 'Link GitHub so repos appear in the wizard.'},
  ]}
/>

## Deploy your Docker Capsule

1. **Open the capsule wizard**

   Open your Space. Click **+** and select **New Capsule**.

2. **Choose Docker Capsule**

   Select **Docker Capsule**, your Team, and Space. Click **Next**.

3. **Choose plan**

   On **Plan**, select a plan. Click **Next**.

4. **Select the Git source**

   On **Source**, select **Git repository**, your repository, and **Branch**. Click **Next**.

5. **Set the build paths**

   On **Deploy**, set **Dockerfile location** and **Docker build context** if the Dockerfile is not at the repository root. Then enter **Capsule Name**.

6. **Create the capsule**

   Click **Create Capsule**. The capsule is created, and its first build starts on **Builds**.

## Troubleshooting

<details>
<summary>The UI does not match these steps</summary>

Confirm you are signed in to the correct Team and Space, then run through the steps again from the start.

</details>
