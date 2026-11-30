---
slug: "/products/docker-capsule/monitor"
title: "How to Monitor a Docker Container"
description: >-
  Monitor your Docker Capsule on Code Capsules and track CPU, memory, network, and storage metrics for your container from the Metrics tab.
sidebar_label: Monitor
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Monitor metrics

View usage metrics for your Docker Capsule on the **Metrics** tab.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/create-a-docker-capsule', label: '🛠️ Docker Capsule', description: 'Create the Capsule first.'},
  ]}
/>


## View your metrics

1. **Open the Capsule**

   Open the Space and select the Docker Capsule.

2. **Open Metrics**

   Click the **Metrics** tab. CPU, memory, and request charts load for the capsule.

## Troubleshooting

<details>
<summary>Metrics show no data</summary>

New capsules may need a few minutes of traffic or runtime before charts populate. Confirm the capsule is on and serving requests.

</details>
