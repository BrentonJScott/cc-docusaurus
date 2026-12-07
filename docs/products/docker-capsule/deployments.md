---
doc_type: how-to
slug: "/products/docker-capsule/deployments"
title: "How to manage Docker container deployments"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
description: >-
  Manage Docker Capsule deployments on Code Capsules: change the source, choose a deployment strategy, read build logs, and roll back to a previous build.
sidebar_label: Deployments
doc_version: drift
---

# How to manage Docker container deployments

Every Docker Capsule deploy creates a build, whether Code Capsules [builds your Dockerfile from Git](/products/docker-capsule/git/builds/) or [pulls an existing image](/products/docker-capsule/image/updates/). This page covers the deployment settings and build history that work the same way for both.

## Prerequisites

- Code Capsules account. Sign up and open your Personal Team.
- A Space. Create a Space to deploy into.
- [Docker Capsule](/products/docker-capsule/git/deploy). Create the Capsule first.

## Steps

1. **Open Deploy**

   Select the **Deploy** tab for source settings and deployment history.

2. **Change source**

   Select **Edit** in **Capsule Branch** (Git) or **Capsule Image** (image) to change the repository, branch or image reference. Saving starts a new build.

3. **Pick a strategy**

   Set the deployment strategy for how new builds replace the running revision.

4. **Roll back**

   From build history, redeploy a previous successful build when you need to undo a release.

### Deploy tab

Open the **Deploy** tab to manage your capsule's source and deployment settings.

#### Change the source

Select **Edit** in the **Capsule Branch** (Git) or **Capsule Image** (image) section to:

- Change the repository or branch, for a capsule deployed from Git
- Change the image reference, for a capsule deployed from a container image

Saving a new source starts a new build and deploy.

#### Deployment strategy

The **Deployment strategy** controls how Code Capsules updates the capsule when a new build completes.

| Strategy                     | Behaviour                                        | Best for                                         |
| ---------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| **Rolling update** (default) | New replicas start before old ones are removed   | Web applications with zero-downtime requirements |
| **Recreate**                 | All existing replicas stop before new ones start | Apps that cannot run two versions simultaneously |

Select **Edit** next to **Deployment Strategy** to change this setting. Saving does not restart or redeploy the capsule. The new strategy takes effect on the next deploy.

#### Recent builds

The **Builds** panel on the **Deploy** tab lists recent builds. Select **View Logs** to open build output in the **Builds** tab, or select **Deploy** on a previous successful build to roll back.

Code Capsules retains a limited number of successful builds per capsule. The **Deploy** tab shows how many successful builds are stored (for example, `3 / 5 successful builds`).

### Build lifecycle

| Status        | Description                                       |
| ------------- | ------------------------------------------------- |
| **Starting**  | Build queued and initialising                     |
| **Building**  | Capsule is being built                            |
| **Succeeded** | Build completed and capsule running automatically |
| **Failed**    | Build encountered an error — check the build log  |
| **Cancelled** | Build was stopped before completion               |
| **Timed out** | Build exceeded the allowed duration               |

### View build logs

Open the **Builds** tab to view build history and logs:

- Select a build from the list on the left
- Read the full build log on the right

From the **Deploy** tab, select **View Logs** on a recent build to jump to the same view.

### Roll back to a previous build

To roll back:

1. Open the **Deploy** tab.
2. Find a successful build that is not currently deployed.
3. Select **Deploy**.

Rolling back uses an existing build — it does not trigger a new build or pull. Successful deployments use your configured [deployment strategy](#deployment-strategy).

## Troubleshooting

<details>
<summary>Cannot start a new build</summary>

Wait for the current build to finish or cancel it.

</details>

<details>
<summary>Build or deploy fails</summary>

For a capsule deployed from Git, see [Troubleshooting builds](/products/docker-capsule/git/builds/). For a capsule deployed from an existing image, see [Image deploy fails](/products/docker-capsule/image/updates/). If the deploy succeeds but your application does not work at runtime, see [Logs](/products/docker-capsule/logs/) and [Container requirements](/products/docker-capsule/container-requirements/).

</details>
