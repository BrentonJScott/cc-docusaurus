---
slug: "/products/backend-capsule"
description: >-
  Deploy, configure, scale, and monitor server-side applications and APIs with
  Code Capsules Backend Capsules.
title: "Backend Application Hosting"
sidebar_label: "Backend Capsule"
doc_type: reference
relates_to:
  - repo: TODO
    paths:
      - TODO
---

import DocCardList from '@theme/DocCardList';

# Everything About Hosting Your Backend Application

Deploy, configure, scale, and monitor server-side applications and APIs with Code Capsules Backend Capsules.

## Overview

Host and scale server-side applications and APIs on Code Capsules. Backend Capsules support Python, Node.js, Go, Java, Ruby, PHP, and .NET with automatic language detection and builds from your Git repository.

For applications with a custom `Dockerfile`, see the [Docker Capsule](/docs/products/docker-capsule/) documentation.

## Guides

| Guide | What it covers |
| --- | --- |
| [Build and Deploy](/docs/products/backend-capsule/deploy/) | Supported languages, frameworks, and deployment steps |
| [Supported Runtimes](/docs/products/backend-capsule/supported-runtimes/) | Language versions and runtime pinning |
| [Configure](/docs/products/backend-capsule/configure/) | Environment variables, build settings, and runtime options |
| [Scale](/docs/products/backend-capsule/scale/) | Allocate resources as your traffic grows |
| [Monitor](/docs/products/backend-capsule/monitor/) | View metrics and performance data |
| [Logs](/docs/products/backend-capsule/logs/) | Access build and runtime logs |
| [Alerting](/docs/products/alerting/) | Set up notifications for capsule events |
| [Add a Procfile](/docs/products/backend-capsule/add-procfile/) | Customize the start command for your app |

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/deploy/', label: '🛠️ Build and Deploy', description: 'Deploy your application step by step.'},
    {type: 'link', href: '/docs/products/backend-capsule/supported-runtimes/', label: '📋 Supported Runtimes', description: 'Check language versions and how to pin them.'},
    {type: 'link', href: '/docs/products/backend-capsule/configure/', label: '🛠️ Configure your Capsule', description: 'Set build, runtime and environment options.'},
    {type: 'link', href: '/docs/products/docker-capsule/', label: '📦 Docker Capsule', description: 'Deploy an app with its own Dockerfile.'},
  ]}
/>
