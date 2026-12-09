---
doc_type: how-to
slug: "/products/backend-capsule/scale"
title: "How to scale a backend application"
relates_to:
  - repo: TODO
    paths:
      - TODO
description: >-
  Scale your Backend Capsule on Code Capsules by allocating more CPU and memory as your app traffic grows.
sidebar_label: Scale
doc_version: drift
---

# How to scale a backend application

Change CPU, RAM, replicas, or storage for your Backend Capsule.

## Prerequisites

- 👤 Code Capsules account. Sign up and open your Personal Team.
- 📦 A Space. Create a Space to deploy into.
- 🛠️ Backend Capsule. Create the Capsule first.

## Steps

1. **Open the Capsule**

   Open the Capsule.

2. **Open Scale**

   Select the **Scale** tab.

3. **Edit resources**

   Select **Edit**.

4. **Adjust resources**

   Choose a plan on the Scale screen. Each plan lists its CPU, RAM, and replicas. To set your own values, choose **Custom**, then adjust **CPU**, **RAM**, or **Replica Scale**.

5. **Save**

   Select **Save**.

6. **Confirm the change**

   Confirm. The capsule redeploys or resizes with the new resources showing on **Scale**.

## Troubleshooting

<details>
<summary>Save is disabled</summary>

Some capsule types require the capsule to be on a paid plan or to be stopped before scaling storage. Check the message on the Scale tab.

</details>
