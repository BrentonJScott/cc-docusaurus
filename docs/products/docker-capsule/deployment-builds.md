---
slug: "/products/docker-capsule/deployment-builds"
title: "Deployment Builds Explained"
description: >-
  Learn how many successful builds Code Capsules keeps for each Docker Capsule.
sidebar_label: Deployment Builds
doc_version: drift
doc_type: explanation
---

import DocCardList from '@theme/DocCardList';

# Deployment Builds Explained

Learn how many successful builds Code Capsules keeps for each Docker Capsule.

## Overview

Code Capsules keeps a limited number of successful builds for each Docker Capsule. The **Deploy** tab shows how many are stored, such as `3 / 5 successful builds`.

## Why it matters

Each stored successful build is a version you can redeploy when you need to undo a release.

{/* TODO: Add who this is for. The source material does not say. */}

## How it works

Code Capsules retains a limited number of successful builds per capsule.

{/* TODO: Explain what happens to older builds once the limit is reached. The source material does not say. */}

## When to use it

{/* TODO: Add when to choose or plan around this, and the trade-offs. The source material does not say. */}

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/docker-capsule/deployments', label: '🛠️ Manage Your Deployments', description: 'Redeploy a stored successful build from the Deploy tab.'},
    {type: 'link', href: '/docs/products/docker-capsule/deployment-reference', label: '📋 Deployment Reference', description: 'Look up deployment strategies and build statuses.'},
  ]}
/>
