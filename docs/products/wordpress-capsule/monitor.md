---
doc_type: how-to
slug: "/products/wordpress-capsule/monitor"
title: "How to monitor a WordPress site"
relates_to:
  - repo: TODO
    paths:
      - TODO
description: >-
  Monitor your WordPress Capsule using built-in Prometheus metrics for nginx, PHP-FPM, and WordPress application health.
sidebar_label: Monitor
doc_version: drift
---

# How to monitor a WordPress site

View usage metrics for your WordPress Capsule on the **Metrics** tab.

## Prerequisites

- 👤 Code Capsules account. Sign up and open your Personal Team.
- 📦 A Space. Create a Space to deploy into.
- 🛠️ WordPress Capsule. Create the Capsule first.

## Steps

1. **Open the Capsule**

   Open the Space and select the WordPress Capsule.

2. **Open Metrics**

   Select the **Metrics** tab. CPU, memory, and request charts load for the capsule.

3. **Confirm usage data**

   Change the time range if the UI offers one. Values update for the selected period.

## Troubleshooting

<details>
<summary>Metrics show no data</summary>

A capsule that has just been created may need a few minutes of traffic or runtime before charts populate. Confirm the capsule is on and serving requests.

</details>
