---
slug: "/products/backend-capsule/configure"
description: "Configure a Backend Capsule in the Config tab."
title: "How to Configure a Backend Application"
sidebar_label: "Configure"
doc_type: how-to
relates_to:
  - repo: BrentonJScott/codecaps-site
    paths:
      - src/app/features-legacy/dashboard/capsules/components/capsule-config/**
      - src/app/shared/legacy-components/environment-variables/**
      - src/app/features-legacy/dashboard/capsules/components/capsule-binds/**
---

import DocCardList from '@theme/DocCardList';

# How to Configure a Backend Application

Configure a Backend Capsule in the **Config** tab.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/deploy/', label: '🛠️ A deployed backend app', description: 'Deploy your application as a Backend Capsule first.'},
  ]}
/>

## Steps

1. **Edit the build settings**

   In the **Capsule Parameters** section, click **Edit** next to **Build**. Set **Project Path**, which defaults to `/`, or **Run Command**. Leave **Run Command** empty to use the default command for the Capsule type, or enter a custom command, such as `npm start` for Node.js. Click **Save**, then confirm. Saving rebuilds your code and deploys the result, which can take a few minutes.

2. **Edit the runtime settings**

   Click **Edit** next to **Runtime**. Set **Network Port**, which defaults to `3000`. Your app must listen on this port. To set a health check, choose **Automatic** or **Manual** for **Health Check**, and enter the **Endpoint** your app responds to, such as `/health`. With **Manual**, also set **Timeout (seconds)** and **Time to First Check (seconds)**. Click **Save**, then confirm. Saving redeploys the capsule without starting a new build.

3. **Add environment variables**

   Click **Key/Val Editor** or **Text Editor** in the top-right corner of the table. Enter the variable's **Name** and **Value**, then click **Save**. To view current values, click **show** in the top-right corner of the table.

4. **Connect a Database Capsule**

   In the **Data capsules** section, click **View** next to the Database Capsule. Click **+** next to the `Connection string` variable to create a `DATABASE_URL` environment variable in your Backend Capsule.

5. **Connect a Persistent Storage Capsule**

   Click **Bind** next to the **Persistent Storage Capsule**. Code Capsules creates a `PERSISTENT_STORAGE_DIR` environment variable that tells your Backend Capsule where to access the Persistent Storage Capsule.

## Troubleshooting

<details>
<summary>The app doesn't respond after a deploy</summary>

The app isn't listening on the **Network Port** set in the **Runtime** settings. Configure your app to listen on that port, which defaults to `3000`.

</details>
