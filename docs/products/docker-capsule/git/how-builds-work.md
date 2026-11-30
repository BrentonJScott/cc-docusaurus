---
slug: "/products/docker-capsule/git/how-builds-work"
title: "How Docker Capsule Builds Work"
description: >-
  How Code Capsules builds a Docker Capsule from Git: what starts a build, and what each build does before it deploys.
sidebar_label: "How builds work"
doc_version: drift
doc_type: explanation
---

import DocCardList from '@theme/DocCardList';

# How Docker Capsule Builds Work

How Code Capsules builds a Docker Capsule from Git: what starts a build, and what each build does before it deploys.

## Overview

When your Docker Capsule is [deployed from Git](/docs/products/docker-capsule/git/deploy/), Code Capsules builds a new image from your repository each time a build starts, then deploys it. A build starts when the capsule is created, when you start one yourself, when a push arrives with auto-deploy on, or when you change the Dockerfile path or build context.

## Why it matters

Each build uses the code on your linked branch at the time it runs, so the app you deploy matches your repository. This page is for anyone who deploys a Docker Capsule from Git and wants to know what starts a build and what each build does.

## How it works

Each build clones your branch, runs `docker build` with your Dockerfile path and context, and stores the image. The new image deploys only when the build succeeds.

A build starts in these cases:

- When a Docker Capsule is created with a linked repository, Code Capsules starts a first build on its own.
- When you start a build from the **Deploy** tab.
- When you push to the linked branch and auto-deploy is on.
- When you change the **Docker File** or **Docker Build Context**.

## When to use it

This page helps when you want to know why a build started, or why a new version did not deploy. With auto-deploy on, every push starts a build. With auto-deploy off, builds start only when you trigger them.

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/docker-capsule/git/builds', label: '🛠️ Build your Dockerfile', description: 'Steps to start, configure, and check a build.'},
    {type: 'link', href: '/docs/products/docker-capsule/git/build-settings', label: '📋 Build settings', description: 'Auto-deploy values and the default.'},
  ]}
/>
