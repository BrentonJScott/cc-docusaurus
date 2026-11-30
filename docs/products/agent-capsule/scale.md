---
slug: "/products/agent-capsule/scale"
title: "How to Scale an AI Agent"
description: >-
  Scale your Agent Capsule on Code Capsules by allocating more CPU and memory as your AI agent workload grows.
sidebar_label: Scale
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Scale Your AI Agent

Scale your Agent Capsule on Code Capsules by allocating more CPU and memory as your AI agent workload grows.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/create-an-agent-capsule', label: '🛠️ Agent Capsule', description: 'Create the Capsule first.'},
  ]}
/>

## Scale your Agent capsule

1. **Open the Scale tab**

   Open your Agent Capsule and select the **Scale** tab.

2. **Edit resources**

   On **Scale**, click **Edit**. Set **CPU**, **RAM**, **Storage**, and **Replicas**.

3. **Save**

   On **Scale**, click **Save** and confirm. The new resources are saved and show on **Scale**.

## Troubleshooting

<details>
<summary>Save is disabled</summary>

Some capsule types require the capsule to be on a paid plan or to be stopped before scaling storage. Read the message on the **Scale** tab, which names the requirement that blocks saving.

</details>
