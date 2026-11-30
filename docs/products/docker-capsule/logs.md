---
slug: "/products/docker-capsule/logs"
title: "How to View Logs for a Docker Container"
description: >-
  View build, runtime, and access logs for your Docker Capsule.
sidebar_label: Logs
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# How to View Logs for a Docker Container

View build, runtime, and access logs for your Docker Capsule.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/create-a-docker-capsule', label: '🛠️ Docker Capsule', description: 'Create the Capsule first.'},
  ]}
/>


## View your Docker Capsule logs

1. **Open the Capsule**

   Open the Space and select the Docker Capsule.

2. **Open Logs**

   Click the **Logs** tab.

3. **Read the log streams**

   Open **Build logs**, **Capsule logs** (runtime logs), and **Access logs**. After a deploy, scroll to the latest entries. You see build, runtime, and access log entries.

## Troubleshooting

<details>
<summary>Build logs are empty</summary>

Trigger a new build from the **Deploy** tab or push to the connected branch, then refresh **Build logs**.

</details>
