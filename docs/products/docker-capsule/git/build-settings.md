---
slug: "/products/docker-capsule/git/build-settings"
title: "Build Settings Reference"
description: >-
  The auto-deploy values for a Docker Capsule built from Git, and the default for each.
sidebar_label: "Build settings"
doc_version: drift
doc_type: reference
---

import DocCardList from '@theme/DocCardList';

# Build Settings Reference

The auto-deploy values for a Docker Capsule built from Git, and the default for each.

## Overview

Auto-deploy is turned on by default for a Docker Capsule deployed from Git.

## Auto-deploy

Auto-deploy controls whether a push to the linked Git branch starts a new build.

| Setting          | Behavior                                                                |
| ---------------- | ----------------------------------------------------------------------- |
| **On** (default) | Each push to the linked branch triggers a new build                     |
| **Off**          | Git pushes are ignored. Builds start only when triggered manually       |

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/docker-capsule/git/builds', label: '🛠️ Build your Dockerfile', description: 'Turn on auto-deploy and start a build.'},
    {type: 'link', href: '/docs/products/docker-capsule/git/how-builds-work', label: '💡 How builds work', description: 'What starts a build and what each build does.'},
  ]}
/>
