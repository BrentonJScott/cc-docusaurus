---
slug: "/products/docker-capsule/image/change-the-image"
title: "How to Change the Image of a Docker Capsule"
description: >-
  Point an image-based Docker Capsule at a different image reference. When you finish, saving the new image starts a new deploy.
sidebar_label: "Change the Image"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Change the Image of Your Docker Capsule

Point an image-based Docker Capsule at a different image reference. When you finish, saving the new image starts a new deploy.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/create-a-docker-capsule', label: '🛠️ Docker Capsule', description: 'Create the Capsule first.'},
  ]}
/>

## Change your Docker image

1. **Edit the image source**

   On **Deploy**, click **Edit** in the **Capsule Source** section.

2. **Enter the new image**

   Enter a new **Image reference**.

3. **Save the image**

   Click **Save**, then confirm. Saving a different image starts a new deploy.

## Troubleshooting

<details>
<summary>Image deploy fails</summary>

The **Image reference** is misspelled, the tag does not exist, or the image is private. Check the spelling and tag, and confirm the image is public on a supported registry, such as Docker Hub or GitHub Container Registry.

</details>
