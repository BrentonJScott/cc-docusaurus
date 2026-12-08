---
doc_type: how-to
slug: "/frontend/angular"
description: >-
  Deploy an Angular application on Code Capsules. When you finish, the first
  build is in progress on the Deploy tab Builds section.
title: "How to host an Angular application"
relates_to:
  - repo: TODO  # needs someone with access to the code repo
    paths:
      - TODO
sidebar_label: "Angular"
doc_version: drift
---

# How to host an Angular application

Deploy an Angular application on Code Capsules. When you finish, the first build is in progress on the **Deploy** tab **Builds** section.

## Prerequisites

- Code Capsules account. Sign up and open your Personal Team.
- Fork `demo-angular`. Fork `codecapsules-io/demo-angular` on GitHub.
- A Space. Create a Space to deploy into.
- GitHub connected. Link GitHub so the fork appears in the wizard.

## Steps

1. Open the Space for this app.
2. Select the yellow **+**.
3. Select **New Capsule**.
4. Choose **Frontend Capsule** on **Capsule Details**.
5. Choose your Team.
6. Choose your Space.
7. Select **Next**.
8. Select **Static** on **Hosting**.
9. Select **Next**.
10. Select **Free** on **Plan**.
11. Select **Next**.
12. Select `codecapsules-io/demo-angular` as the **Git Repository** on **Configure**.
13. Select the branch `main`.
14. Select **Next**.
15. Set **Build Command** to `npm run build` on **Deploy**.
16. Set **Path to static content** to the build output folder. To find it, check `outputPath` for your project in `angular.json`, or the output folder named in the build log. For `codecapsules-io/demo-angular` that is `dist/ng4-complete-guide`.
17. Select **Create Capsule**.
18. Open **Builds** on the capsule **Deploy** tab. The first build is in progress or queued.

## Troubleshooting

<details>
<summary>The <strong>Git Repository</strong> dropdown is empty</summary>

You have not connected GitHub, or the fork is missing from the granted repositories. Follow [Configure Git for Code Capsules](/docs/shared/configure-git-for-code-capsules) and confirm `codecapsules-io/demo-angular` is listed.

</details>

<details>
<summary>The build fails because <code>dist/ng4-complete-guide</code> is missing</summary>

The Angular project in `codecapsules-io/demo-angular` outputs to `dist/ng4-complete-guide`. Set **Path to static content** to that folder exactly.

</details>