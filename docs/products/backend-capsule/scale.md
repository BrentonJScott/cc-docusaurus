---
slug: "/products/backend-capsule/scale"
description: "Scale your Backend Capsule on Code Capsules by allocating more CPU and memory as your app traffic grows."
title: "How to scale a backend application"
sidebar_label: "Scale"
doc_type: how-to
relates_to:
  - repo: BrentonJScott/codecaps-site
    paths:
      - src/app/features-legacy/dashboard/capsules/components/capsule-scale/**
      - src/app/shared/legacy-components/capsule-plan/standard-capsule-plan/**
---

import DocCardList from '@theme/DocCardList';

# How to scale a backend application

Scale your Backend Capsule on Code Capsules by allocating more CPU and memory as your app traffic grows.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/deploy/', label: '🛠️ A deployed backend app', description: 'Deploy your application as a Backend Capsule first.'},
  ]}
/>

## Steps

1. **Open the Scale tab**

   On the Capsule dashboard, open the **Scale** tab to view the scaling options for your Capsule.

2. **Edit the Capsule Capacity**

   In the **Capsule Capacity** section, select **Edit**.

3. **Choose a plan or custom resources**

   Select a plan, or select **Custom** to adjust the resources to your requirements.

4. **Save the changes**

   Select **Save**. Saving redeploys the capsule with the new resources. It doesn't start a new build.

## Troubleshooting

<details>
<summary>I can't find the Capsule Capacity section</summary>

The **Capsule Capacity** section is on the **Scale** tab of the Capsule dashboard. Open that tab, then select **Edit** in the **Capsule Capacity** section.

</details>
