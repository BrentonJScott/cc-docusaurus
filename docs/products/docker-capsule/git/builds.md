---
slug: "/products/docker-capsule/git/builds"
title: "How to Build Docker Images From Git"
description: >-
  When a build is triggered, a new build of your Docker Capsule starts from your Git repository.
sidebar_label: "Builds & Auto-deploy"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Build and Auto-Deploy Your Dockerfile From Git

When a build is triggered, a new build of your Docker Capsule starts from your Git repository.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
    {type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'},
    {type: 'link', href: '/docs/shared/connect-a-git-provider', label: '🔌 Git provider connected', description: 'Connect the account that holds your repository.'},
    {type: 'link', href: '/docs/shared/create-a-docker-capsule', label: '🛠️ Docker Capsule', description: 'Create the Capsule first.'},
  ]}
/>


## Manage your Docker builds

1. **Enable auto-deploy**

   Toggle the switch in the **Auto Build & Deploy** section of the **Deploy** tab, so pushes to the linked branch start a new build.

2. **Trigger a manual build**

   Open the **Deploy** tab, click **Build & Deploy**, then confirm. Use this when you need a rebuild without a Git push.

3. **Set the Docker File path**

   Only when the Dockerfile is not at the repository root, set **Docker File** and **Docker Build Context** on the **Config** tab. Changing either one starts a new build.

4. **Check the build**

   Open the **Builds** tab to follow the build log. The new build from your repository is in progress.

## Troubleshooting

<details>
<summary>Build fails immediately</summary>

Confirm a repository is linked to the capsule. Check that the linked branch exists and contains your Dockerfile.

</details>

<details>
<summary>Docker build errors</summary>

Read the full build log in the **Builds** tab, then verify the [**Docker File**](/docs/products/docker-capsule/configure-reference/#docker-file-examples) path and [**Docker Build Context**](/docs/products/docker-capsule/configure-concepts/) in the **Config** tab. To test the build locally, run `docker build -f <dockerfile-path> <context-path>`.

</details>

<details>
<summary>Missing files in build context</summary>

If your Dockerfile references files outside the configured build context, the build fails. Check the [**Docker Build Context**](/docs/products/docker-capsule/configure-concepts/) in the **Config** tab, or move the files inside the context.

</details>

<details>
<summary>Auto-deploy not triggering</summary>

Verify **Auto Build & Deploy** is turned on in the **Deploy** tab. Confirm you pushed to the branch linked to the capsule, not a different branch.

</details>

<details>
<summary>The build succeeds but the app fails at runtime</summary>

See [Logs](/docs/products/docker-capsule/logs/) and [Container requirements](/docs/products/docker-capsule/container-requirements/).

</details>
