---
slug: "/products/backend-capsule/supported-runtimes"
description: "See which language runtimes and versions Code Capsules Backend Capsules support, including Node.js, Python, Go, Java, Ruby, PHP, and .NET, and how to pin one."
title: "Backend runtimes and versions you can use"
sidebar_label: "Supported Runtimes"
doc_type: reference
relates_to: [] # Runtime support is platform-side. No match in BrentonJScott/codecaps-site.
---

import DocCardList from '@theme/DocCardList';

# Backend runtimes and versions you can use

See which language runtimes and versions Code Capsules Backend Capsules support, including Node.js, Python, Go, Java, Ruby, PHP, and .NET, and how to pin one.

## Overview

Backend Capsules automatically detect your application's language from project files (for example, `package.json` for Node.js or `requirements.txt` for Python), install dependencies, and build a runnable image. This page lists the language versions Code Capsules currently supports.

:::info

Runtime versions are resolved at **build time**, not baked into the platform image. When you pin a version line, each build uses the latest patch available on that line. When you do not pin a version, Code Capsules falls back to the platform default line for that language — again using the latest patch on that line when the build runs.

Each language uses a different pin format. A line pin must use the wildcards or version pattern shown in the table below.

:::

Unpinned applications use the latest patch release on the platform default line at build time. This is not a fixed version — if a newer patch is available when your build runs, that version is used. Code Capsules does not move unpinned apps to a new major or minor line when upstream releases one — that only happens when the platform is upgraded.

## Platform

| Property               | Value                                                           |
| ---------------------- | --------------------------------------------------------------- |
| **Operating system**   | Ubuntu 22.04 LTS                                                |
| **Language detection** | Automatic — from project configuration files in your repository |

Code Capsules inspects version hints in your project (for example, the `engines` field in `package.json` or a `.python-version` file). Each build resolves a runtime version in this order:

1. Your app's explicit pin (project file or environment variable)
2. The platform default line for that language (if no pin exists)

## Supported language runtimes

The table below lists each supported version line, the platform default when your project does not specify a version, and the format to use when pinning a line.

| Language               | Supported version lines    | Unpinned default           | Line pin format                                          |
| ---------------------- | -------------------------- | -------------------------- | -------------------------------------------------------- |
| **Node.js**            | 18.x.x, 20.x.x, 22.x.x, 24.x.x | Latest patch on **24.x**   | `24.x.x` in `package.json`                               |
| **Python**             | 3.10.x, 3.11.x, 3.12.x, 3.13.x | Latest patch on **3.13.x** | `3.13` in `.python-version`                              |
| **Go**                 | 1.x                            | Latest patch on **1.25.x** | `1.25.x` using `GOOGLE_GO_VERSION`                         |
| **Java**               | 11, 17, 21                     | Latest patch on **21**     | `21` using `GOOGLE_RUNTIME_VERSION`                        |
| **Ruby**               | 3.1.x, 3.2.x, 3.3.x, 3.4.x     | Latest patch on **3.4.x**  | `ruby 3.4.9p0` in `Gemfile.lock`, or `3.4.9` using an env var |
| **PHP**                | 8.1.x, 8.2.x, 8.3.x, 8.4.x     | Latest patch on **8.4.x**  | `8.4.*` in `composer.json`                               |
| **.NET**               | 6.x, 7.x, 8.x                  | Latest patch on **8.x**    | `8.*.*` in `global.json` or env var                      |

:::info

If your application requires a runtime or OS package not listed above, deploy with a [Docker Capsule](/docs/products/docker-capsule/) and your own `Dockerfile`.

:::

## Platform upgrades and pins

| Scenario                                                           | Behaviour                                                                           |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Platform moves to a new default line, app unpinned                 | App uses the new default line on the next build                                     |
| Platform moves to a new default line, app pinned to a version line | App continues using the pinned line                                                 |
| New major release published upstream, app unpinned                 | App stays on the current platform default until Code Capsules upgrades the platform |
| Patch release on your pinned line, app pinned to that line         | App uses the newer patch on the next build                                          |
| Patch release on your pinned line, app pinned to an exact version  | App continues using the exact pinned version                                        |

## Common frameworks

These frameworks are commonly deployed on Backend Capsules. Framework versions come from your dependency files, not from the platform.

| Framework                | Language | Deployment guide                           |
| ------------------------ | -------- | ------------------------------------------ |
| Express.js               | Node.js  | [Express.js](/backend/node.js/express.js/) |
| Django                   | Python   | [Django](/backend/python/django/)          |
| Flask                    | Python   | [Flask](/backend/python/flask/)            |
| Java (Spring and others) | Java     | [Java](/backend/java/)                     |
| Go                       | Go       | [Go](/backend/go/go/)                      |

## Server-side JavaScript frameworks

Applications that need a persistent Node.js server at runtime — including SSR and full-stack frameworks — belong on a **Backend Capsule** or a [Docker Capsule](/docs/products/docker-capsule/), not a Frontend Capsule.

| Framework             | Capsule type    | Guide                                          |
| --------------------- | --------------- | ---------------------------------------------- |
| Next.js (with server) | Backend Capsule | [Next.js](/frontend/next.js/)                  |
| Nuxt with Nitro       | Backend Capsule | [Nuxt3 and Nitro](/tutorials/nuxt3-and-nitro/) |

## Applications outside supported runtimes

If you need a runtime, OS package, or build step not listed above, deploy with a [Docker Capsule](/docs/products/docker-capsule/) and your own `Dockerfile`.

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/pin-runtime-version/', label: '🛠️ Pin a runtime version', description: 'Pin a language version for each build.'},
    {type: 'link', href: '/docs/products/backend-capsule/deploy/', label: '🛠️ Build and Deploy', description: 'Deploy an app in a supported language.'},
    {type: 'link', href: '/docs/products/backend-capsule/configure/', label: '🛠️ Configure your Capsule', description: 'Set the run command, port and environment variables.'},
    {type: 'link', href: '/docs/products/backend-capsule/add-procfile/', label: '🛠️ Add a Procfile', description: 'Define custom processes for Python and other apps.'},
  ]}
/>
