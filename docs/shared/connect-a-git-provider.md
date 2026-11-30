---
slug: "/shared/connect-a-git-provider"
title: "How to Connect a Git Provider"
description: >-
  Connect the account that holds your repository to Code Capsules. When you finish, your repository appears in the Git Repository dropdown in the capsule wizard.
sidebar_label: "Connect a Git Provider"
doc_version: drift
doc_type: how-to
---

import DocCardList from '@theme/DocCardList';

# Connect a Git Provider

Connect the account that holds your repository to Code Capsules. When you finish, your repository appears in the **Git Repository** dropdown in the capsule wizard.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/create-an-account', label: '👤 Code Capsules account', description: 'Sign up and open your Personal Team.'},
  ]}
/>

## Connect your Git provider

1. **Open Git configuration**

   In the capsule wizard, on **Connect a Git Repository**, click **Configure Git for Code Capsules**.

2. **Sign in to your Git provider**

   Complete the GitHub sign-in flow when prompted.

3. **Grant repository access**

   Grant access to the repository that holds your code. Private repositories are supported once your account is connected.

4. **Confirm the repository list**

   Open the **Git Repository** dropdown. Your repository is listed.

## Troubleshooting

<details>
<summary>The Git Repository dropdown is empty</summary>

Your account is not connected, or the repository was not included in the access grant. Repeat the steps above and confirm the repository is selected.

</details>
