---
slug: "/products/docker-capsule/container-requirements"
title: "Docker Container Runtime Requirements"
description: >-
  Make sure your container runs on a Code Capsules Docker Capsule: listen on the network port, bind to 0.0.0.0, start your app, and read the PORT variable.
sidebar_label: "Container Requirements"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Make Your Container Ready for Code Capsules

Make sure your container runs on a Code Capsules Docker Capsule: listen on the network port, bind to 0.0.0.0, start your app, and read the PORT variable.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/deploy-from-git', label: '🛠️ Deploy from Git', description: 'Build from a Dockerfile.'},
    {type: 'link', href: '/docs/shared/deploy-from-image', label: '🛠️ Deploy from image', description: 'Use a public image.'},
  ]}
/>

## Meet your container requirements

1. **Listen on the network port**

   Make your application listen on the capsule [Network port](/docs/products/docker-capsule/configure-concepts/#network-port) (default `3000`). If your image ignores `PORT`, for example `nginx` on port `80`, set the **Network port** to match the image.

2. **Bind to all interfaces**

   Listen on `0.0.0.0`, not `127.0.0.1` or `localhost`, so the platform can route traffic into the container.

3. **Start on launch**

   Define `CMD` or `ENTRYPOINT` in your image so it starts your application when the capsule runs.

4. **Read PORT**

   Read the `PORT` environment variable when possible so you can change the network port in **Config** without rebuilding. Node.js, Flask, and Gunicorn examples appear in this guide's history on the repository; bind with `$PORT` or `process.env.PORT` / `os.environ["PORT"]`.

5. **Deploy the capsule**

   Deploy your container with the guide you chose in Prerequisites. When the capsule is running, open its URL and check that your app responds.

## Troubleshooting

<details>
<summary>The capsule URL does not respond</summary>

Confirm the app binds to `0.0.0.0` and the **Network port** matches the port the process listens on. Check [Logs](/docs/products/docker-capsule/logs/).

</details>
