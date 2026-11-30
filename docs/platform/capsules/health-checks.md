---
slug: "/platform/capsules/health-checks"
title: "How to Configure Health Checks"
description: >-
  Turn on an HTTP health check for a Capsule. When you finish, the health check
  settings are saved on the Capsule.
sidebar_label: "Health checks"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Configure Health Checks

Turn on an HTTP health check for a Capsule. When you finish, the health check settings are saved on the Capsule.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/deploy-a-docker-capsule', label: '🛠️ A Docker Capsule', description: 'Deploy a Docker Capsule first.'},
  ]}
/>

## Configure your health check

1. **Open Config**

   Open the Docker Capsule and click the **Config** tab.

2. **Set the health check**

   In **Capsule Parameters**, click **Edit** next to **Runtime**. Set **Health Check** to **Automatic** and **Endpoint** to `/health`. Your application must respond with HTTP status `200`–`399` on that path.

3. **Save the settings**

   Click **Save**, then confirm. The capsule redeploys without a new build.

4. **Confirm the saved settings**

   In **Capsule Parameters**, **Runtime** shows **Health Check** as **Automatic** and **Endpoint** as `/health`.

## Troubleshooting

<details>
<summary>Replicas never become healthy</summary>

Add a `GET /health` route that returns `200` quickly. Do not protect `/health` with application login. See [Configure a Docker Capsule](/docs/products/docker-capsule/configure) for Manual timeout settings if startup takes longer than 10 seconds.

</details>