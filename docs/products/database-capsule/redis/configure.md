---
slug: "/products/database-capsule/redis/configure"
title: "How to Configure a Redis Database"
description: >-
  Update database settings for a Redis Capsule on the Config tab. When you finish, your saved settings are visible on the capsule.
sidebar_label: Configure
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Configure Your Redis Database

Update database settings for a Redis Capsule on the **Config** tab. When you finish, your saved settings are visible on the capsule.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/create-a-redis-capsule', label: '🛠️ Redis Capsule', description: 'Create the Capsule first.'},
  ]}
/>

## Configure your Redis database

1. **Open Config**

   In your Space, open the Redis Capsule and click the **Config** tab.

2. **Edit the database settings**

   On **Config**, click **Edit**, change the settings you need, and click **Save**.

3. **Confirm the saved settings**

   Return to **Config**. The updated database settings you saved are shown.

## Troubleshooting

<details>
<summary>Changes did not save</summary>

Refresh the Capsule page and confirm you clicked **Save** on the correct section. Some changes start a rebuild or redeploy that takes a few minutes.

</details>

