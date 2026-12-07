---
doc_type: how-to
slug: "/products/docker-capsule/scale"
title: "How to scale a Docker container"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
description: >-
  Scale your Docker Capsule on Code Capsules by adding replicas or allocating more CPU, memory, and GPU as your application traffic grows.
sidebar_label: Scale
doc_version: drift
---

# How to scale a Docker container

Change CPU, RAM, replicas, or storage for your Docker Capsule.

## Prerequisites

- Code Capsules account. Sign up and open your Personal Team.
- A Space. Create a Space to deploy into.
- [Docker Capsule](/products/docker-capsule/git/deploy). Create the Capsule first.

## Steps

1. **Open Scale**

   Open the Capsule and select the **Scale** tab.

2. **Edit resources**

   Select **Edit**.

3. **Adjust resources**

   Adjust **CPU**, **RAM**, **Storage**, or **Replicas** as offered for this capsule type.

4. **Save**

   Select **Save**.

5. **Confirm**

   Confirm the change. The capsule redeploys or resizes with the new resources showing on **Scale**.

## Troubleshooting

<details>
<summary>Save is disabled</summary>

Some capsule types require the capsule to be on a paid plan or to be stopped before scaling storage. Check the message on the **Scale** tab.

</details>
