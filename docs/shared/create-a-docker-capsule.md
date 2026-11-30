---
slug: "/shared/create-a-docker-capsule"
title: "How to Create a Docker Capsule"
description: >-
  Create a Docker Capsule in your Space. When you finish, the capsule is in your Space, ready to deploy from Git or an image.
sidebar_label: "Create a Docker Capsule"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Create a Docker Capsule

Create a Docker Capsule in your Space. When you finish, the capsule is in your Space, ready to deploy from Git or an image.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
  ]}
/>

## Create your Docker Capsule

1. **Open the capsule wizard**

   Open your Space. Click **+** and select **New Capsule**.

2. **Choose Docker Capsule**

   Select **Docker Capsule**, your Team, and Space. Click **Next**.

3. **Choose plan**

   On **Plan**, select a plan. Click **Next**.

4. **Choose the source**

   On **Source**, select **Git repository** or **Container image**, then click **Next**. The source-specific steps are in [Deploy a Dockerfile From Git](/docs/products/docker-capsule/git/deploy) and [Deploy an Existing Docker Image](/docs/products/docker-capsule/image/deploy).

5. **Create the capsule**

   On **Deploy**, enter **Capsule Name**, then click **Create Capsule**. Code Capsules creates the Docker Capsule in your Space.

## Troubleshooting

<details>
<summary>The Space you want isn't in the Space list</summary>

You need a Space before you start the capsule wizard. Create one with [Create a Space](/docs/shared/create-a-space), then start again.

</details>
