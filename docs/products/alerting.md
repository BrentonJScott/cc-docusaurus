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
  ]}
/>

## Set up your deployment notifications

1. **Open notifications**

   Open **Notifications** in the dashboard menu.

2. **Enable deployment notifications**

   Turn on both the in-app alert and the email alert for the deployment-completion event.

3. **Save preferences**

   Click **Save Preferences**. Reload the page; your toggles match what you saved.

4. **Verify a deployment notification**

   Deploy a capsule. When the deployment completes, you receive a notification in the app and by email.

## Troubleshooting

<details>
<summary>Email alerts never arrive</summary>

Confirm email notifications are enabled for each event and your account email on **Account** is correct. Check spam folders.

</details>
