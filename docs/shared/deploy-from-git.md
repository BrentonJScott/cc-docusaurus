---
slug: "/shared/deploy-from-git"
title: "How to Prepare a Repository to Deploy From Git"
description: >-
  Put a Dockerfile in a Git repository that Code Capsules can connect to. When you finish, the repository is listed in the capsule wizard, ready to deploy.
sidebar_label: "Deploy from Git"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# How to Prepare a Repository to Deploy From Git

Put a Dockerfile in a Git repository that Code Capsules can connect to. When you finish, the repository is listed in the capsule wizard, ready to deploy.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/configure-git-for-code-capsules', label: '🔌 GitHub connected', description: 'Link GitHub so repos appear in the wizard.'},
    {type: 'link', href: '/docs/shared/container-requirements', label: '📋 Container requirements', description: 'Port, 0.0.0.0, and CMD.'},
  ]}
/>

## Prepare your repository

1. **Add a Dockerfile**

   Put a `Dockerfile` in the repository. If it isn't at the root, note its path for **Dockerfile location** in the capsule wizard.

2. **Push the repository to GitHub**

   Commit the Dockerfile and push it to the branch you want to deploy, such as `main`.

3. **Confirm the repository is listed**

   On **Source** in the capsule wizard, select **Git repository** and open the **Git Repository** dropdown. To create the capsule, follow [Deploy a Dockerfile From Git](/docs/products/docker-capsule/git/deploy). Your repository appears in the list.

## Troubleshooting

<details>
<summary>The repository is missing from the Git Repository dropdown</summary>

GitHub isn't connected, or the repository wasn't granted access. Follow [Configure Git for Code Capsules](/docs/shared/configure-git-for-code-capsules) and confirm the repository is selected.

</details>
