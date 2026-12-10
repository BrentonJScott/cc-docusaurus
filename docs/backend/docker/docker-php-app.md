---
doc_type: how-to
slug: "/backend/docker/docker-php-app"
title: "How to host a PHP application with Docker"
relates_to:
  - repo: codecapsules-io/demo-php-docker
    paths:
      - TODO
description: >-
  Deploy the PHP demo app to a Docker Capsule and see it building in the Builds tab.
sidebar_label: "Docker PHP App"
doc_version: drift
---

# How to host a PHP application with Docker

Deploy the PHP demo app to a Docker Capsule and see it building in the Builds tab.

## Prerequisites

- 👤 Code Capsules account. Sign up and open your Personal Team.
- 🍴 Fork `demo-php-docker`. Fork `codecapsules-io/demo-php-docker` to your GitHub account.
- 📦 A Space. Create a Space to deploy into.
- 🔌 GitHub connected. Give Code Capsules access to your `demo-php-docker` fork.

## Steps

1. **Start a Docker Capsule**

   In your Space, select **+** to add a new capsule.

2. **Choose the capsule type**

   Choose **Docker Capsule** on **Capsule Details**.

3. **Choose your Team**

   Choose your Team.

4. **Choose your Space**

   Choose your Space.

5. **Select Next**

   Select **Next**.

6. **Choose the plan**

   On **Plan**, choose **Basic**.

7. **Select Next**

   Select **Next**.

8. **Connect the repository**

   On **Source Code**, choose your `demo-php-docker` fork as the **Git Repository**.

9. **Choose the branch**

   Choose `main` as the **Branch**.

10. **Select Next**

    Select **Next**.

11. **Set the Docker settings**

   On **Build and Deploy Settings**, leave the defaults unchanged.

12. **Create the capsule**

   Select **Create Capsule**.

13. **Check the first build**

   Open the **Builds** tab. The first build is in progress.

## Troubleshooting

<details>
<summary>The Repository dropdown doesn't list `demo-php-docker`</summary>

Code Capsules doesn't have access to your fork. Add the repository to the Code Capsules GitHub app, then reopen the capsule wizard.

</details>

<details>
<summary>The app doesn't respond after the build finishes</summary>

The capsule isn't listening on the app's port. On the **Config** tab, select **Edit** next to **Runtime** in **Capsule Parameters**, set **Network Port** to `80`, select **Save**, then restart the capsule. The app is served on the `/api` route.

</details>
