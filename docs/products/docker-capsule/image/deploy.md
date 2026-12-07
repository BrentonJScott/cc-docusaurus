---
doc_type: how-to
slug: "/products/docker-capsule/image/deploy"
title: "How to deploy an existing Docker image"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
description: >-
  Deploy a public container image to a Docker Capsule. When you finish, Pull & Deploy has started the first image import on the Deploy tab.
sidebar_label: Deploy
doc_version: drift
---

# How to deploy an existing Docker image

Run a public image from Docker Hub, GitHub Container Registry, or another public registry. When you finish, **Pull & Deploy** has started on the **Deploy** tab.

## Prerequisites

- Code Capsules account. Sign up and open your Personal Team.
- A Space. Create a Space to deploy into.
- [Container requirements](/products/docker-capsule/container-requirements). Port and listen address.

## Steps

1. Open your Space.
2. Select **+**.
3. Select **New Capsule**.
4. Select **Docker Capsule**.
5. Select your Team.
6. Select your Space.
7. Select **Next**.
8. Select a plan on **Plan**.
9. Select **Next**.
10. Select **Container image** on **Source**.
11. Enter the image reference, for example `nginx:1.27` or `ghcr.io/org/app:v1`.
12. Select **Next**.
13. Confirm the image on **Deploy**.
14. Enter the **Capsule Name**.
15. Select **Create Capsule**.
16. Open **Deploy**.
17. Select **Pull & Deploy**.
18. Confirm. Progress shows on **Builds** as **Image import**.
19. Open the capsule URL on **Details**.
20. Set the [Network port](/products/docker-capsule/configure/#network-port) to match the image.

For later changes, use [Image Updates](/products/docker-capsule/image/updates/) and [Deployments](/products/docker-capsule/deployments/).

## Troubleshooting

<details>
<summary>Image deploy fails</summary>

Confirm the registry is public and the tag exists. See [Image deploy fails](/products/docker-capsule/image/updates/#image-deploy-fails).

</details>