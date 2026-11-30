---
slug: "/products/alerting"
description: >-
  Enable deployment-completion alerts. When you finish, you receive a notification when a deployment completes.
title: "How to Set Up Deployment Notifications"
sidebar_label: "Notifications"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Set Up Deployment Notifications

Enable deployment-completion alerts. When you finish, you receive a notification when a deployment completes.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/deploy-a-docker-capsule', label: '🛠️ A deployed Capsule', description: 'Deploy a Capsule to receive notifications for.'},
  ]}
/>

## Set up your deployment notifications

1. **Open notifications**

   Open **Alerting** or **Notifications** in the dashboard menu.

2. **Enable deployment notifications**

   Turn on in-app alerts, email alerts, or both for the deployment-completion event.

3. **Save preferences**

   Click **Save Preferences**. Reload the page; your toggles match what you saved.

4. **Verify a deployment notification**

   When your next deployment completes, you receive a notification.

## Troubleshooting

<details>
<summary>Email alerts never arrive</summary>

Confirm email notifications are enabled for each event and your account email on **Account** is correct. Check spam folders.

</details>
