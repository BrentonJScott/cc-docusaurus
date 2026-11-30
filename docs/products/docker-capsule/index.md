---
slug: "/products/docker-capsule"
title: "Docker Container Hosting"
description: >-
  Run containerized apps on Code Capsules with a Docker Capsule, built from your own Dockerfile or deployed from an existing public container image.
sidebar_label: "Docker Capsule"
doc_version: drift
doc_type: reference
---

import DocCardList from '@theme/DocCardList';

# Docker Container Hosting

Run containerized apps on Code Capsules with a Dockerfile in Git or a public container image.

## Overview

Docker Capsules host applications you package as containers, and Code Capsules handles networking, scaling, and operations. You choose **Git repository** or **Container image** as the source when you create the capsule, and you cannot switch later without creating a new capsule.

## Choose how to deploy

| | [From Git](/docs/products/docker-capsule/git/deploy/) | [From an existing image](/docs/products/docker-capsule/image/deploy/) |
| --- | --- | --- |
| **You provide** | A Git repository with a `Dockerfile` | A public container image |
| **Who builds it** | Code Capsules builds the image | You build and publish the image |
| **First deploy** | Starts automatically when the capsule is created | Requires **Pull & Deploy** after create |
| **Updates** | Auto-deploy on push to your branch | **Pull & Deploy** for a newer tag |
| **Best for** | Apps built from source | CI-built or published images |

Each capsule uses one source type: **Git repository** or **Container image**.

## Documentation

| Topic | What it covers |
| --- | --- |
| [Container requirements](/docs/products/docker-capsule/container-requirements/) | Port binding and process model |
| [Deploy from Git](/docs/products/docker-capsule/git/deploy/) | Dockerfile and create flow |
| [Builds & Auto-deploy](/docs/products/docker-capsule/git/builds/) | Builds, Dockerfile path, context |
| [Deploy from image](/docs/products/docker-capsule/image/deploy/) | Public image deploy |
| [Image updates](/docs/products/docker-capsule/image/updates/) | Change image or tag |
| [Deployments](/docs/products/docker-capsule/deployments/) | Strategy, history, rollback |
| [Configure](/docs/products/docker-capsule/configure/) | Port, env vars, data capsules |
| [Scale](/docs/products/docker-capsule/scale/) | CPU, memory, replicas |
| [Monitor](/docs/products/docker-capsule/monitor/) | Metrics |
| [Logs](/docs/products/docker-capsule/logs/) | Runtime and access logs |

## Guides

| Guide | What it deploys |
| --- | --- |
| [How to Deploy a Dockerfile From Git](/docs/products/docker-capsule/git/deploy/) | A Dockerfile in a Git repository |
| [How to Deploy an Existing Docker Image](/docs/products/docker-capsule/image/deploy/) | A public container image |

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/docker-capsule/git/deploy', label: '🛠️ Deploy from Git', description: 'Build from a Dockerfile.'},
    {type: 'link', href: '/docs/products/docker-capsule/image/deploy', label: '🛠️ Deploy from image', description: 'Run a public container image.'},
  ]}
/>