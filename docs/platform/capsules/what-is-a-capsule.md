---
slug: "/platform/capsules/what-is-a-capsule"
description: "A Capsule is the deployable unit on Code Capsules: a container for your app, database, or storage. Learn how Capsules work."
title: "What is a Capsule?"
sidebar_label: "What Is a Capsule?"
doc_type: explanation
relates_to:
  - repo: BrentonJScott/codecaps-site
    paths:
      - src/app/features-legacy/dashboard/capsules/components/capsule-info/**
      - src/app/features-legacy/dashboard/capsules/dash-capsules-layout/**
---

import DocCardList from '@theme/DocCardList';

# What is a Capsule?

A Capsule is the deployable unit on Code Capsules: a container for your app, database, or storage. Learn how Capsules work.

## Overview

**Capsules** provide the computational power to run your applications. Teams and Spaces are organizational tools, and Capsules are where the build and deployment happen. Capsules can run both frontend and backend applications.

## Why it matters

Teams, Spaces, and Capsules form the foundation of Code Capsules. While Teams and Spaces are organizational tools, Capsules are where the actual build and deployment happen. They connect to your GitHub repositories and host your applications, so they are the part of the platform where your code runs.

## How it works

### Build and deploy

When a Capsule is created, it automatically builds and deploys. The exception is a Docker Capsule deployed from a container image, which you deploy by clicking **Pull & Deploy** on the **Deploy** tab. You can monitor the build process by navigating to the **Logs** tab, or by clicking **View build log** under the **Build and Deploy** tab.

### Subdomain

When a Capsule is deployed, an HTTPS subdomain is generated for it. Find the public URL on the **Details** page, with the **Copy public URL** button. Click the subdomain to open the link in a new tab.

## When to use it

Create a Capsule for each application, database, or storage service you want to host. Turn a Capsule off during periods of inactivity to reduce costs, or to pause it while you add or update environment variables. To do either, toggle the switch at the top-right of the **Capsule Details** view, next to **Live Website**.

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/platform/capsules/add-a-capsule/', label: '🛠️ Add a Capsule', description: 'Create a Capsule from a repository and a plan.'},
    {type: 'link', href: '/docs/platform/capsules/remove-a-capsule/', label: '🛠️ Remove a Capsule', description: 'Delete a Capsule you no longer need.'},
    {type: 'link', href: '/docs/platform/capsules/turn-off-a-capsule/', label: '🛠️ Turn off a Capsule', description: 'Stop a Capsule to pause it or update its environment variables.'},
    {type: 'link', href: '/docs/platform/capsules/how-to-add-a-custom-domain/', label: '🛠️ Add a custom domain', description: 'Point your own domain at a Capsule.'},
    {type: 'link', href: '/docs/platform/capsules/health-checks/', label: '💡 Health checks', description: 'How Code Capsules decides which replicas get traffic.'},
  ]}
/>
