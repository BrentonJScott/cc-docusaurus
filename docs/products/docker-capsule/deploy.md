---
doc_type: explanation
slug: "/products/docker-capsule/deploy"
title: "Deploy a Docker Capsule"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
description: >-
  Choose Git or an existing image to deploy a Docker Capsule.
sidebar_label: "Deploy"
doc_version: drift
---

# Deploy a Docker Capsule

Choose Git or an existing image to deploy a Docker Capsule.

## Why it matters

The source you choose decides who builds your image. With Git, Code Capsules builds the image from your `Dockerfile`. With an image, you build and publish the image yourself.

## How it works

Docker Capsules deploy from a **Git repository** with a `Dockerfile` or from a **public container image**. A Git deploy starts its first build when the capsule is created. An image deploy also starts its first import when the capsule is created. Select **Pull & Deploy** to pull the tag again later.

To deploy either way, you need a Code Capsules account and a Space. For a Git deploy, GitHub must also be connected so your repositories appear in the wizard.

### If the UI does not match the guides

Confirm you are signed in to the correct Team and Space, then run through the guide again from the start.

## Related

- [Deploy from Git](/products/docker-capsule/git/deploy). Build from a Dockerfile in your repo.
- [Deploy from image](/products/docker-capsule/image/deploy). Pull a public container image.
- [Docker overview](/products/docker-capsule/index). When to use Docker Capsules.
