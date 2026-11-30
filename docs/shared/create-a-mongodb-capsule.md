---
slug: "/shared/create-a-mongodb-capsule"
title: "How to Create a MongoDB Capsule"
description: >-
  Create a MongoDB Capsule so you have a database to monitor or upgrade.
sidebar_label: "Create a MongoDB Capsule"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Create a MongoDB Capsule

Create a MongoDB Capsule so you have a database to monitor or upgrade.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
  ]}
/>

## Create your MongoDB Capsule

1. **Start the capsule wizard**

   In your Space, click **+** and select **New Capsule**.

2. **Choose the database type, Team, and Space**

   On **Capsule Details**, choose the MongoDB database type (`Dedicated` or `Shared`), your Team, and your Space. Click **Next**.

3. **Choose the plan and version**

   Choose a plan and a MongoDB version. Click **Next**.

4. **Create the capsule**

   Enter a **Capsule Name** and click **Create Capsule**.

5. **Check the build**

   Open the capsule and select the **Deploy** tab, then open **Builds**. The database capsule build is in progress.

## Troubleshooting

<details>
<summary>The build does not appear on Builds</summary>

The capsule was not created. Return to the wizard, confirm you entered a **Capsule Name**, and click **Create Capsule**.

</details>
