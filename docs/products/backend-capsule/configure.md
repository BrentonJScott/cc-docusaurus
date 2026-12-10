---
slug: "/products/backend-capsule/configure"
description: "Configure a Backend Capsule in the Config tab."
title: "How to configure a backend application"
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

# How to configure a backend application

Configure a Backend Capsule in the **Config** tab.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/deploy/', label: '🛠️ A deployed backend app', description: 'Deploy your application as a Backend Capsule first.'},
  ]}
/>

## Steps

1. **Select Edit next to Build**

   In the **Capsule Parameters** section, select **Edit** next to **Build**.

2. **Set the build command**

   Set **Project Path**, which defaults to `/`, or set **Run Command**. Leave **Run Command** empty to use the default command for the Capsule type, or enter a custom command, such as `npm start` for Node.js.

3. **Save the build settings**

   Select **Save**, then confirm. Saving rebuilds your code and deploys the result, which can take a few minutes.

4. **Select Edit next to Runtime**

   Select **Edit** next to **Runtime**.

5. **Set the network port**

   Set **Network Port**, which defaults to `3000`. Your app must listen on this port.

6. **Choose a health check type**

   To set a health check, choose **Automatic** or **Manual** for **Health Check**. With **Manual**, also set **Timeout (seconds)** and **Time to First Check (seconds)**.

7. **Enter the health check endpoint**

   Enter the **Endpoint** your app responds to, such as `/health`.

8. **Save the runtime settings**

   Select **Save**, then confirm. Saving redeploys the capsule without starting a new build.

9. **Select Key/Val Editor or Text Editor**

   In the top-right corner of the table, select **Key/Val Editor** or **Text Editor**.

10. **Enter the variable name and value**

    Enter the variable's **Name** and **Value**.

11. **Save the variable**

    Select **Save**.

12. **View current values**

    To view current values, select **show** in the top-right corner of the table.

13. **Connect a Database Capsule**

    In the **Data capsules** section, select **View** next to the Database Capsule. Select **+** next to the `Connection string` variable to create a `DATABASE_URL` environment variable in your Backend Capsule.

14. **Connect a Persistent Storage Capsule**

    Select **Bind** next to the **Persistent Storage Capsule**. Code Capsules creates a `PERSISTENT_STORAGE_DIR` environment variable that tells your Backend Capsule where to access the Persistent Storage Capsule.

## Troubleshooting

<details>
<summary>The app doesn't respond after a deploy</summary>

The app isn't listening on the **Network Port** set in the **Runtime** settings. Configure your app to listen on that port, which defaults to `3000`.

</details>
