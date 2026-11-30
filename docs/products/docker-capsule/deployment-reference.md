---
slug: "/products/docker-capsule/deployment-reference"
title: "Docker Capsule Deployment Reference"
description: >-
  Look up the deployment strategies and build statuses for a Docker Capsule and what each one means.
sidebar_label: Deployment Reference
doc_version: drift
doc_type: reference
---

import DocCardList from '@theme/DocCardList';

# Docker Capsule Deployment Reference

Look up the deployment strategies and build statuses for a Docker Capsule and what each one means.

## Overview

Every Docker Capsule deploy creates a build, whether Code Capsules builds your Dockerfile from Git or pulls an existing image. The strategies and build statuses below apply to both.

## Deployment strategy

The **Deployment strategy** controls how Code Capsules updates the capsule when a new build completes.

| Strategy                     | Behavior                                         | Best for                                         |
| ---------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| **Rolling update** (default) | New replicas start before old ones are removed   | Web applications with zero-downtime requirements |
| **Recreate**                 | All existing replicas stop before new ones start | Apps that cannot run two versions simultaneously |

- Saving the deployment strategy does not restart or redeploy the capsule.
- The new strategy takes effect on the next deploy.

## Build statuses

| Status        | Description                                       |
| ------------- | ------------------------------------------------- |
| **Starting**  | Build queued and initializing                     |
| **Building**  | Capsule is being built                            |
| **Succeeded** | Build completed and capsule running automatically |
| **Failed**    | Build encountered an error — check the build log  |
| **Cancelled** | Build was stopped before completion               |
| **Timed out** | Build exceeded the allowed duration               |

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/docker-capsule/deployments', label: '🛠️ Manage Your Deployments', description: 'Change the source and strategy, and see build history.'},
    {type: 'link', href: '/docs/products/docker-capsule/deployment-builds', label: '💡 Deployment Builds Explained', description: 'How many successful builds are kept for a capsule.'},
  ]}
/>
