---
slug: "/products/backend-capsule/deploy"
description: "Deploy server-side applications and APIs on Code Capsules with support for Python, Node.js, Go, Java, and Docker."
title: "How to deploy a backend application"
sidebar_label: "Build and Deploy"
doc_type: how-to
relates_to:
  - repo: BrentonJScott/codecaps-site
    paths:
      - src/app/features-legacy/create-content/pages/create-backend-capsule/**
      - src/app/features-legacy/dashboard/capsules/components/capsule-info/**
---

import DocCardList from '@theme/DocCardList';

# How to deploy a backend application

Deploy server-side applications and APIs on Code Capsules with support for Python, Node.js, Go, Java, and Docker.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/supported-runtimes/', label: '📋 Supported runtimes', description: 'Check that your language and version are supported.'},
  ]}
/>

## Steps

1. **Check that your language is supported**

   Backend Capsules detect your language automatically from your repository, install its dependencies, and build a runnable image. Check that your language and version are listed on the [Supported Runtimes](/docs/products/backend-capsule/supported-runtimes/) page.

2. **Open the guide for your language or framework**

   - **Python:** [Python](/backend/python/python/), [Django](/backend/python/django/), [Flask](/backend/python/flask/)
   - **Popular languages and frameworks:** [Express.js](/backend/node.js/express.js/), [Java](/backend/java/), [Go](/backend/go/)
   - **Other deployment guides:** [All Backend Deployment Guides](/backend/)

   Follow the guide for your application to finish the deployment.

3. **Deploy a Docker application as a Docker Capsule**

   If your application has its own `Dockerfile`, deploy it as a [Docker Capsule](/docs/products/docker-capsule/). Docker Capsules build from your `Dockerfile` instead of detecting your language. Start with the [Docker Capsule documentation](/docs/products/docker-capsule/), or use a guide such as [Docker PHP App](/backend/docker/docker-php-app/).

## Troubleshooting

<details>
<summary>The Backend Capsule doesn't detect my language</summary>

Your language or version isn't in the supported runtimes list. Deploy the app as a Docker Capsule with your own `Dockerfile` instead.

</details>
