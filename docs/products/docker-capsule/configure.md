---
slug: "/products/docker-capsule/configure"
title: "How to Configure a Docker Container"
description: >-
  Update the capsule parameters and environment variables of a Docker Capsule on Code Capsules. When you finish, your saved values appear on the Config tab.
sidebar_label: Configure
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Configure Your Docker Container

Update the capsule parameters and environment variables of a Docker Capsule on Code Capsules. When you finish, your saved values appear on the **Config** tab.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/deploy-a-docker-capsule', label: '🛠️ Docker Capsule', description: 'Create the Capsule first.'},
  ]}
/>

## Configure your Docker container

1. **Open Config**

   In your Space, open the Docker Capsule and click the **Config** tab.

2. **Save the build parameters**

   In **Capsule Parameters**, click **Edit** next to **Build**. Set the following:

   - **Docker File**: the path to your Dockerfile from the repository root (the default is `/Dockerfile`).
   - **Docker Build Context**: the directory used as the build context (the default is `/`).

   Click **Save**, then confirm. Saving rebuilds and deploys the capsule.

3. **Save the runtime parameters**

   In **Capsule Parameters**, click **Edit** next to **Runtime**. Set the following:

   - **Network port**: the port your application listens on (the default is `3000`).
   - **Health Check**: the health check to use.
   - **Endpoint**: the path your application responds to.

   Click **Save**, then confirm. Saving redeploys the capsule without a new build.

4. **Save the environment variables**

   In the environment variables section of **Config**, click **Key/Val Editor**. Enter:

   - **Name**: the variable name.
   - **Value**: the variable value.

   Click **Save**. The capsule restarts, and on **Config**, **Capsule Parameters** shows your new **Build** and **Runtime** values and the environment variables list shows your new names and values.

## Troubleshooting

<details>
<summary>Changes did not save</summary>

Some changes start a rebuild or redeploy that takes a few minutes. Refresh the Capsule page and confirm you clicked **Save** on the correct section.

</details>
