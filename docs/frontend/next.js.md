---
doc_type: how-to
slug: "/frontend/next.js"
description: >-
  Deploy a server-rendered Next.js application on Code Capsules. When you
  finish, the first build is in progress on the Deploy tab Builds section.
title: "How to host a Next.js app"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
sidebar_label: "Next.js"
doc_version: drift
---

# How to host a Next.js app

Deploy a server-rendered Next.js application on Code Capsules. When you finish, the first build is in progress on the **Deploy** tab **Builds** section.

## Prerequisites

- Code Capsules account. Sign up and open your Personal Team.
- Fork `demo-nextjs`. Fork `codecapsules-io/demo-nextjs` on GitHub.
- A Space. Create a Space to deploy into.
- GitHub connected. Link GitHub so the fork appears in the wizard.

## Steps

1. Open the Space for this app.
2. Select the yellow **+**.
3. Select **New Capsule**.
4. Choose **Backend Capsule** on **Capsule Details**.
5. Choose your Team.
6. Choose your Space.
7. Select **Next**.
8. Select **Basic**, **Standard** or **Premium** on **Plan**. Backend Capsules have no Free plan.
9. Select **Next**.
10. Select `codecapsules-io/demo-nextjs` as the **Git Repository** on **Configure**.
11. Select the branch `main`.
12. Select **Next**.
13. Leave **Run Command** empty on **Deploy**.
14. Select **Create Capsule**.
15. Open **Builds** on the capsule **Deploy** tab. The first build is in progress or queued.

## Troubleshooting

<details>
<summary>The <strong>Git Repository</strong> dropdown is empty</summary>

You have not connected GitHub, or the fork is missing from the granted repositories. Follow [Configure Git for Code Capsules](/docs/shared/configure-git-for-code-capsules) and confirm `codecapsules-io/demo-nextjs` is listed.

</details>

<details>
<summary>You need a static Next.js export instead of a server</summary>

A Next.js static export belongs on a Frontend Capsule with static hosting. See [Deploy a Static Frontend](/products/frontend-capsule/static/deploy/).

</details>