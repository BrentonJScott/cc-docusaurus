---
slug: "/shared/deploy-a-docker-capsule"
title: "How to Deploy a Docker Capsule"
description: >-
  Deploy a Docker Capsule so you have a running capsule to configure.
sidebar_label: "Deploy a Docker Capsule"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Deploy a Docker Capsule

Deploy a Docker Capsule so you have a running capsule to configure.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/connect-github', label: '🔌 GitHub connected', description: 'Link GitHub so repos appear in the wizard.'},
  ]}
/>

## Deploy your Docker Capsule

1. **Open the capsule wizard**

   Open your Space. Click **+** and select **New Capsule**.

2. **Choose Docker Capsule**

   On **Capsule Details**, select **Docker Capsule**, your Team, and Space. Click **Next**.

3. **Choose plan**

   On **Plan**, select a plan. Click **Next**.

4. **Select Git source**

   On **Source**, select the **Git Repository** and **Branch** that contain your Dockerfile. Click **Next**.

5. **Set build paths**

   On **Deploy**, set **Dockerfile location** and **Docker build context** if the Dockerfile is not at the repository root, then enter **Capsule Name**.

6. **Create the capsule**

   Click **Create Capsule**.

7. **Confirm the first build**

   Open the **Builds** section of the **Deploy** tab. The first build for the new capsule is in progress.

## Troubleshooting

<details>
<summary>The build fails immediately</summary>

The Dockerfile path or build context is wrong. Open **Builds**, read the log, and correct the **Dockerfile location** and **Docker build context** in the capsule's **Config** tab.

</details>
