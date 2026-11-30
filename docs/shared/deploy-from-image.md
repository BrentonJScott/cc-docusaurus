---
slug: "/shared/deploy-from-image"
title: "How to Prepare a Public Container Image"
description: >-
  Choose a public container image that Code Capsules can pull and run. When you finish, the image reference is entered in the capsule wizard, ready to deploy.
sidebar_label: "Deploy from Image"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# How to Prepare a Public Container Image

Choose a public container image that Code Capsules can pull and run. When you finish, the image reference is entered in the capsule wizard, ready to deploy.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/container-requirements', label: '📋 Container requirements', description: 'Port and listen address.'},
  ]}
/>

## Prepare your image

1. **Choose a public image**

   Use an image from Docker Hub, GitHub Container Registry, or another public registry. The registry must be public.

2. **Confirm the tag exists**

   Use a tag that exists in the registry, such as `nginx:1.27` or `ghcr.io/org/app:v1`.

3. **Enter the image reference**

   On **Source** in the capsule wizard, select **Container image** and enter the image reference. The reference appears in the field. To pull and deploy it, follow [Deploy an Existing Docker Image](/docs/products/docker-capsule/image/deploy).

## Troubleshooting

<details>
<summary>Image deploy fails</summary>

Confirm the registry is public and the tag exists. See [Image deploy fails](/docs/products/docker-capsule/image/updates/).

</details>
