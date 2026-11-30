---
slug: "/products/docker-capsule/image/updates"
title: "How to Update a Deployed Docker Image"
description: >-
  Pull and deploy a newer version of your image tag on an image-based Docker Capsule. When you finish, the new image version is pulled and running.
sidebar_label: "Image Updates"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Keep Your Container Image Up to Date

Pull and deploy a newer version of your image tag on an image-based Docker Capsule. When you finish, the new image version is pulled and running.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/create-a-docker-capsule', label: '🛠️ Docker Capsule', description: 'Create the Capsule first.'},
  ]}
/>


## Update your Docker image

1. **Pull a new version**

   On **Deploy**, click **Pull & Deploy**, then confirm to pull the configured tag again and deploy.

2. **Read the deployed digest**

   On **Deploy**, compare **Deployed digest** with the registry to confirm which revision is live.

3. **Check the new version is running**

   If the tag now points to a newer version of the image, that version is deployed and the capsule runs it.

## Troubleshooting

<details>
<summary>Image deploy fails</summary>

The **Image reference** is misspelled, the tag does not exist, or the image is private. Check the spelling and tag, and confirm the image is public on a supported registry, such as Docker Hub or GitHub Container Registry.

</details>

<details>
<summary>Newer image not deployed</summary>

Publishing a new image does not update your capsule, so click **Pull & Deploy** to pull the tag again. If you reference an image by digest, change the **Image reference** to deploy a different version.

</details>

<details>
<summary>The image deploys but the app does not respond</summary>

See [Logs](/docs/products/docker-capsule/logs/) and [Container requirements](/docs/products/docker-capsule/container-requirements/).

</details>
