---
doc_type: how-to
slug: "/products/docker-capsule/git/deploy"
title: "How to deploy a Dockerfile from Git"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
description: >-
  Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the first build is running on the Deploy tab Builds section.
sidebar_label: Deploy
doc_version: drift
---

# How to deploy a Dockerfile from Git

Deploy from Git when Code Capsules should build your image from the repository `Dockerfile`. For a pre-built image, see [Deploy an existing image](/products/docker-capsule/image/deploy/).

## Prerequisites

- Code Capsules account. Sign up and open your Personal Team.
- A Space. Create a Space to deploy into.
- GitHub connected. Link GitHub so repos appear in the wizard.
- [Container requirements](/products/docker-capsule/container-requirements). Port, `0.0.0.0`, and `CMD`.

## Steps

1. Open your Space.
2. Select **+**.
3. Select **New Capsule**.
4. Select **Docker Capsule**.
5. Select your Team.
6. Select your Space.
7. Select **Next**.
8. Select a plan on **Plan**.
9. Select **Next**.
10. Select **Git repository** on **Source**.
11. Select the **Git Repository**.
12. Select the **Branch**.
13. Select **Next**.
14. If the Dockerfile is not at the repository root, set **Dockerfile location** on **Deploy**.
15. If the Dockerfile is not at the repository root, set **Docker build context**.
16. Enter the **Capsule Name**.
17. Select **Create Capsule**. Code Capsules links the repo, assigns a hostname, and starts the first build on **Builds**.
18. Open the capsule URL on **Details**.

To tune the capsule, see [Builds & Auto-deploy](/products/docker-capsule/git/builds/) and [Deployments](/products/docker-capsule/deployments/). Example tutorials: [Flask Docker App](/backend/docker/flask-docker-app/), [Docker PHP App](/backend/docker/docker-php-app/), [Docker Laravel App](/backend/docker/docker-laravel-app/), [Caddy Docker Site](/backend/docker/caddy-docker-site/).

## Troubleshooting

<details>
<summary>The build fails immediately</summary>

Open **Builds** and read the log. Confirm the Dockerfile path and [container requirements](/products/docker-capsule/container-requirements/).

</details>

<details>
<summary>Changes did not save</summary>

Refresh the Capsule page and confirm you selected **Save** on the correct section.

</details>