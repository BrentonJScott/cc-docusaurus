---
slug: "/shared/back-up-a-mongodb-database"
title: "How to Back Up a MongoDB Database"
description: >-
  Take a manual backup of a MongoDB Capsule so you can restore it if a change goes wrong.
sidebar_label: "Back up a MongoDB database"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Back Up Your MongoDB Database

Take a manual backup of a MongoDB Capsule so you can restore it if a change goes wrong.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/create-a-mongodb-capsule', label: '🛠️ MongoDB Capsule', description: 'Create the Capsule first.'},
  ]}
/>

## Back up your MongoDB database

1. **Open the capsule**

   On your **Space**, open your MongoDB Capsule.

2. **Create a manual backup**

   Open the capsule's backup options and create a manual backup.

3. **Confirm the backup**

   Wait until the backup shows as completed.

## Troubleshooting

<details>
<summary>The backup does not complete</summary>

The backup is still running. Wait a few minutes and check its status again.

</details>
