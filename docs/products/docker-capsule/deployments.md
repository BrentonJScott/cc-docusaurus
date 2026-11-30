---
slug: "/products/docker-capsule/deployments"
title: "How to Manage Docker Container Deployments"
description: >-
  Change a Docker Capsule's source and deployment strategy, and see its build history and deployment settings on the Deploy tab.
sidebar_label: Deployments
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Manage Your Docker Deployments

Change a Docker Capsule's source and deployment strategy, and see its build history and deployment settings on the Deploy tab.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/create-a-docker-capsule', label: '🛠️ Docker Capsule', description: 'Create the Capsule first.'},
  ]}
/>

## Manage your Docker deployments

1. **Open Deploy**

   Select the **Deploy** tab for source settings and deployment history.

2. **Change source**

   Click **Edit** in **Capsule Source** to change Git repository, branch, or image reference. Saving starts a new build.

3. **Pick a strategy**

   Click **Edit** next to **Deployment Strategy** to change how new builds replace the running revision. Saving does not restart or redeploy the capsule. The new strategy takes effect on the next deploy.

4. **See your build history and settings**

   On the **Deploy** tab, the **Builds** panel lists recent builds, and the tab shows how many successful builds are stored, such as `3 / 5 successful builds`. You see your build history and deployment settings on the **Deploy** tab.

## Troubleshooting

<details>
<summary>Cannot start a new build</summary>

Wait for the current build to finish or cancel it.

</details>

<details>
<summary>Build or deploy fails</summary>

For a capsule deployed from Git, see [Troubleshooting builds](/docs/products/docker-capsule/git/builds/), and for one deployed from an existing image, see [Image deploy fails](/docs/products/docker-capsule/image/updates/). If the deploy succeeds but your application does not work at runtime, see [Logs](/docs/products/docker-capsule/logs/) and [Container requirements](/docs/products/docker-capsule/container-requirements/).

</details>
