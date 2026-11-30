---
slug: "/products/docker-capsule/image/how-image-deploys-work"
title: "Image Deploys Explained"
description: >-
  An image-based Docker Capsule pulls your image from a registry on each deploy and runs it. Each deploy records the Deployed digest of the version that is running.
sidebar_label: "Image Deploys"
doc_version: drift
doc_type: explanation
---

import DocCardList from '@theme/DocCardList';

# Image Deploys Explained

An image-based Docker Capsule pulls your image from a registry on each deploy and runs it. Each deploy records the **Deployed digest** of the version that is running.

## Overview

When your Docker Capsule is deployed from an existing image, Code Capsules pulls your image and runs it. There is no Dockerfile build on Code Capsules. Each pull appears in the **Builds** tab as an **Image import**, with its own log.

## Why it matters

{/* Needs input: the problem this solves and who it is for. Not in the source page. */}

## How it works

Each deploy pulls the image, records **Deployed digest**, and runs the capsule on success. Each deploy runs the exact version of the image that was pulled.

The **Capsule Source** section on the **Deploy** tab shows the **Image** and the **Deployed digest**, which identifies the exact version of the image that is running. Before the first deploy, it shows **Not deployed yet**.

## When to use it

{/* Needs input: when to choose an image deploy over a Git build, and the alternatives. Not in the source page. */}

Publishing a new image to the same tag does not update your capsule automatically, and auto-deploy is not available for image deploys. You pull and deploy each new version yourself.

To build from a Git repository instead, create a new Docker Capsule with **Git repository** as the source. You can't change the source of an existing capsule.

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/docker-capsule/image/deploy/', label: '🛠️ Deploy an image', description: 'Deploy a public container image.'},
    {type: 'link', href: '/docs/products/docker-capsule/image/updates/', label: '🛠️ Update your image', description: 'Pull and deploy a newer version.'},
    {type: 'link', href: '/docs/products/docker-capsule/image/change-the-image/', label: '🛠️ Change the image', description: 'Point the capsule at a different image.'},
    {type: 'link', href: '/docs/products/docker-capsule/deployments/', label: '📋 Deployments', description: 'Deploy history and rollback.'},
  ]}
/>
