---
slug: "/products/docker-capsule/configure"
title: "How to Configure a Docker Container"
description: >-
  Save updated Docker Capsule parameters and environment variables in the Config tab, and see them applied to your capsule.
sidebar_label: Configure
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Configure Your Docker Container

Save updated Docker Capsule parameters and environment variables in the Config tab, and see them applied to your capsule.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/create-a-docker-capsule', label: '🛠️ Docker Capsule', description: 'Create the Capsule first.'},
  ]}
/>


## Configure your Docker capsule

1. **Edit build settings (Git only)**

   In **Capsule Parameters**, click **Edit** next to **Build**. Set **Docker File** and **Docker Build Context**, as described in the [capsule parameters reference](/docs/products/docker-capsule/configure-reference). Save to trigger a rebuild.

2. **Edit runtime settings**

   Click **Edit** next to **Runtime**. Set these values, then see [Docker Capsule settings explained](/docs/products/docker-capsule/configure-concepts) for how they work:

   - **Network port**: the port your application listens on.
   - **Health Check**: **Automatic** or **Manual**.
   - **Endpoint**: the path your application responds to, for example `/health`. Set this when you use a health check.
   - With **Manual**, also set **Timeout (seconds)** and **Time to First Check (seconds)**.

   Click **Save**, then confirm. The capsule redeploys without a new build.

3. **Set environment variables**

   Open the **Config** tab, then click **Key/Val Editor** or **Text Editor** in the **Environment Variables** section. Enter the variable **Name** and **Value**, then click **Save**.

4. **Check your changes**

   **Capsule Parameters** shows your new values, and **Environment Variables** lists your saved variables.

## Troubleshooting

<details>
<summary>Changes did not save</summary>

Refresh the Capsule page and confirm you clicked **Save** on the correct section. Some changes start a rebuild or redeploy that takes a few minutes.

</details>
