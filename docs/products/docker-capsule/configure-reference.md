---
slug: "/products/docker-capsule/configure-reference"
title: "Docker Capsule Configure Reference"
description: >-
  Look up the Build and Runtime capsule parameters, their defaults, Docker File examples, and the platform-injected environment variables.
sidebar_label: "Configure Reference"
doc_version: drift
doc_type: reference
---

import DocCardList from '@theme/DocCardList';

# Docker Capsule Configure Reference

Look up the Build and Runtime capsule parameters, their defaults, Docker File examples, and the platform-injected environment variables.

## Overview

Build settings apply only to capsules deployed from Git. Capsules deployed from an existing image are not built by Code Capsules. Most settings apply to every Docker Capsule.

## Capsule parameters

The **Capsule Parameters** section is split into **Build** and **Runtime**, each with its own **Edit** link.

| Section     | Settings                          | When you save                              |
| ----------- | --------------------------------- | ------------------------------------------ |
| **Build**   | Docker File, Docker Build Context | Rebuilds and deploys the capsule           |
| **Runtime** | Network port, Health Check        | Redeploys the capsule, without a new build |

## Defaults

| Setting              | Default                 |
| -------------------- | ----------------------- |
| Docker File          | `/Dockerfile`           |
| Docker Build Context | `/` (repository root)   |
| Network port         | Port `3000`             |

## Docker File examples

| Repository layout         | Docker File                | Docker Build Context   |
| ------------------------- | -------------------------- | ---------------------- |
| `Dockerfile` at root      | `/Dockerfile`              | `/` _(or leave empty)_ |
| `api/Dockerfile`          | `/api/Dockerfile`          | `/api`                 |
| `services/web/Dockerfile` | `/services/web/Dockerfile` | `/services/web`        |

## Platform variables

Each Docker Capsule receives these variables automatically.

| Variable  | Description                                |
| --------- | ------------------------------------------ |
| `PORT`    | The network port your app should listen on |
| `APP_URL` | The public URL of your capsule             |

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/docker-capsule/configure', label: '🛠️ Configure a Capsule', description: 'Change build, runtime, and environment settings.'},
    {type: 'link', href: '/docs/products/docker-capsule/configure-concepts', label: '💡 Settings Explained', description: 'How the build and runtime settings work.'},
    {type: 'link', href: '/docs/products/docker-capsule/git/deploy', label: '🛠️ Deploy From Git', description: 'Deploy a Dockerfile from a Git repository.'},
    {type: 'link', href: '/docs/products/docker-capsule/image/deploy', label: '🛠️ Deploy an Image', description: 'Deploy an existing container image.'},
    {type: 'link', href: '/docs/products/docker-capsule/container-requirements', label: '📋 Container Requirements', description: 'Make your container ready for Code Capsules.'},
  ]}
/>
