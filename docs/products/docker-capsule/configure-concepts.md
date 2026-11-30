---
slug: "/products/docker-capsule/configure-concepts"
title: "Docker Capsule Settings Explained"
description: >-
  Understand how the build and runtime settings of a Docker Capsule work: the Dockerfile path, build context, network port, and health check.
sidebar_label: "Settings Explained"
doc_version: drift
doc_type: explanation
---

import DocCardList from '@theme/DocCardList';

# Docker Capsule Settings Explained

Understand how the build and runtime settings of a Docker Capsule work: the Dockerfile path, build context, network port, and health check.

## Overview

A Docker Capsule has build settings, which control how your capsule is built from your repository, and runtime settings, which control how traffic reaches your application. Build settings apply only to capsules deployed from Git. Runtime settings apply to every Docker Capsule.

## Why it matters

Your application must listen on the network port when the capsule runs. A health check tells Code Capsules when your application is ready for traffic, and restarts replicas that stop responding. Anyone who deploys a Docker Capsule from Git or from an existing image needs these settings to match how their application runs.

## How it works

### Build settings

The **Docker File** field is the path to your Dockerfile from the repository root. The default is `/Dockerfile`.

The **Docker Build Context** is the directory passed to `docker build` as the build context. The default is the repository root (`/`). Set a subdirectory when your Dockerfile and application code live in a nested folder. The build context can also be a URL to a **public** Git repository. In that case, the repository is downloaded and used as the build context.

Build settings are shown only for capsules [deployed from Git](/docs/products/docker-capsule/git/deploy). Capsules [deployed from an existing image](/docs/products/docker-capsule/image/deploy) are not built by Code Capsules.

### Network port

The **Network Port** is the port your application listens on. Code Capsules routes HTTPS traffic to this port and configures ingress accordingly. The default is port `3000`.

If you deploy an image that always listens on a fixed port, set the network port to match. Code Capsules also injects a `PORT` environment variable set to this value, so your app can read the port at runtime. See [Container requirements](/docs/products/docker-capsule/container-requirements) for how to use `PORT` in your application.

### Health check

A health check tells Code Capsules when your application is ready for traffic. It also restarts replicas that stop responding. Set **Health Check** to **Automatic** or **Manual**, and enter the **Endpoint** your application responds to. With **Manual**, you also set the timeout and the time to the first check.

## When to use it

Deploy from Git when you want Code Capsules to build your capsule from your repository. Build settings apply in this case. Deploy from an existing image when the image is already built. Code Capsules does not build it, so build settings do not apply.

| | Deployed from Git | Deployed from an existing image |
|---|---|---|
| Build settings shown | Yes | No |
| Built by Code Capsules | Yes | No |

Trade-offs such as cost and setup effort are not covered here.

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/docker-capsule/configure', label: '🛠️ Configure a Capsule', description: 'Set build, runtime, and environment settings.'},
    {type: 'link', href: '/docs/products/docker-capsule/configure-reference', label: '📋 Configure Reference', description: 'Look up parameter values and defaults.'},
    {type: 'link', href: '/docs/products/docker-capsule/deployments', label: '💡 Deployments', description: 'Set the capsule source and deployment strategy in the Deploy tab.'},
    {type: 'link', href: '/docs/products/docker-capsule/container-requirements', label: '📋 Container Requirements', description: 'Read the port rules for your container.'},
  ]}
/>
