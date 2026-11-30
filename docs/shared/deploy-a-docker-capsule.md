---
slug: "/shared/deploy-a-docker-capsule"
title: "How to Deploy a Docker Capsule"
description: >-
  Deploy a Docker Capsule so you have a running capsule to configure.
sidebar_label: "Deploy a Docker Capsule"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Deploy a Docker Capsule

Deploy a Docker Capsule so you have a running capsule to configure.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/configure-git-for-code-capsules', label: '🔌 GitHub connected', description: 'Link GitHub so repos appear in the wizard.'},
  ]}
/>

## Deploy your Docker Capsule

1. **Deploy the capsule**

   Follow [Host Your Dockerfile From Git](/docs/products/docker-capsule/git/deploy) from the first step to the last.

2. **Confirm the capsule is running**

   Open the Docker Capsule in your Space. On the **Deploy** tab, open **Builds** and confirm the latest build has finished.

## Troubleshooting

<details>
<summary>The build fails immediately</summary>

The Dockerfile path or build context is wrong. Open **Builds**, read the log, and correct the **Dockerfile location** and **Docker build context** in the capsule's **Config** tab.

</details>
