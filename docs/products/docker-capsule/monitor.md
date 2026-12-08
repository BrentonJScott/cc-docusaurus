---
doc_type: how-to
slug: "/products/docker-capsule/monitor"
title: "How to monitor a Docker container"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
description: >-
  Monitor your Docker Capsule on Code Capsules and track CPU, memory, network, and storage metrics for your container from the Metrics tab.
sidebar_label: Monitor
doc_version: drift
---

# How to monitor a Docker container

View usage metrics for your Docker Capsule on the **Metrics** tab.

## Prerequisites

- Code Capsules account. Sign up and open your Personal Team.
- A Space. Create a Space to deploy into.
- [Docker Capsule](/products/docker-capsule/git/deploy). Create the Capsule first.

## Steps

1. **Open the Capsule**

   Open the Space and select the Docker Capsule.

2. **Open Metrics**

   Select the **Metrics** tab. CPU, memory, and networking charts load for the capsule.

3. **Confirm usage data**

   Change the time range if the UI offers one. Values update for the selected period.

## Troubleshooting

<details>
<summary>Metrics show no data</summary>

New capsules may need a few minutes of traffic or runtime before charts populate. Confirm the capsule is on and serving requests.

</details>
