---
slug: "/products/backend-capsule/logs"
description: "View and stream logs from your Backend Capsule on Code Capsules to monitor requests, debug errors, and track your app in production."
title: "How to View Logs for a Backend Application"
sidebar_label: "Logs"
doc_type: how-to
relates_to:
  - repo: BrentonJScott/codecaps-site
    paths:
      - src/app/features-legacy/dashboard/components/log-options/**
      - src/app/features-legacy/dashboard/components/log-download-modal/**
      - src/app/features-legacy/dashboard/capsules/dash-capsules-layout/**
---

import DocCardList from '@theme/DocCardList';

# How to View Logs for a Backend Application

View and stream logs from your Backend Capsule on Code Capsules to monitor requests, debug errors, and track your app in production.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/deploy/', label: '🛠️ A deployed backend app', description: 'Deploy your application as a Backend Capsule first.'},
  ]}
/>

## Steps

1. **Open the Logs tab**

   On your Backend Capsule's page, open the **Logs** tab to view the Capsule's system logs.

2. **Open the Access Logs tab**

   For Capsules that serve web traffic, open the **Access Logs** tab to view HTTP request logs.

## Troubleshooting

<details>
<summary>I can't find the Access Logs tab</summary>

The **Access Logs** tab appears only for Capsules that serve web traffic. For other Capsules, use the **Logs** tab to view system logs.

</details>
