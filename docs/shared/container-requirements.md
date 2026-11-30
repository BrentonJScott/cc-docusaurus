---
slug: "/shared/container-requirements"
title: "How to Meet the Container Requirements"
description: >-
  Make your container listen on the right port and address so Code Capsules can route traffic to it. When you finish, your container is ready to deploy as a Docker Capsule.
sidebar_label: "Container Requirements"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# How to Meet the Container Requirements

Make your container listen on the right port and address so Code Capsules can route traffic to it. When you finish, your container is ready to deploy as a Docker Capsule.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
  ]}
/>

## Meet your container requirements

1. **Listen on the network port**

   Your app must listen on the capsule **Network port**, which is `3000` by default. For the full list, see [Docker Container Runtime Requirements](/docs/products/docker-capsule/container-requirements/).

2. **Bind to all interfaces**

   Listen on `0.0.0.0`, not `127.0.0.1` or `localhost`, so Code Capsules can route traffic into the container.

3. **Define a start command**

   The image must define `CMD` or `ENTRYPOINT` that starts your app when the capsule runs.

4. **Read the PORT variable**

   Read the `PORT` environment variable when you can, so you can change the **Network port** without rebuilding.

5. **Check the settings before you deploy**

   Confirm the port your app listens on matches the **Network port** on the capsule. Once deployed, the capsule URL responds.

## Troubleshooting

<details>
<summary>The capsule URL does not respond</summary>

The app may bind to `127.0.0.1` or listen on a port other than the **Network port**. Fix the bind address and port, then check [Logs](/docs/products/docker-capsule/logs/).

</details>
