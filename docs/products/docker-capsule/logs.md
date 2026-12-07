---
doc_type: how-to
slug: "/products/docker-capsule/logs"
title: "How to view logs for a Docker container"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
description: >-
  View logs from your Docker Capsule on Code Capsules to monitor container output and access requests and debug issues with your running application.
sidebar_label: Logs
doc_version: drift
---

# How to view logs for a Docker container

View build, runtime, and access logs for your Docker Capsule.

## Prerequisites

- Code Capsules account. Sign up and open your Personal Team.
- A Space. Create a Space to deploy into.
- [Docker Capsule](/products/docker-capsule/git/deploy). Create the Capsule first.

## Steps

1. **Open the Capsule**

   Open the Space and select the Docker Capsule.

2. **Open Logs**

   Select the **Logs** tab.

3. **Check other log types**

   For access logs, open the **Access Logs** tab. For build logs, open the **Builds** tab.

4. **Find the latest entries**

   Scroll to the latest entries after a deploy.

## Troubleshooting

<details>
<summary>Build logs are empty</summary>

Trigger a new build from the **Deploy** tab or push to the connected branch, then refresh **Build logs**.

</details>
