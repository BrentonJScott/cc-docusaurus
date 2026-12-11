---
slug: "/frontend/angular"
doc_type: how-to
description: >-
  Deploy an Angular application on Code Capsules with auto-deployments from a
  specified branch on your GitHub repository.
title: "How to host an Angular application"
sidebar_label: "Angular"
relates_to:
  - repo: codecapsules-io/demo-angular
    paths:
      - angular.json
      - package.json
      - src/**
---

# How to host an Angular application

Deploy an Angular application and learn how to host frontend code on Code Capsules. At the end of the guide, you will have deployed the application and can adapt it to meet your unique needs.

## Prerequisites

- A [Code Capsules](https://www.codecapsules.io/) account and a [GitHub](https://github.com/) account.
- The example application forked to your GitHub account. Sign in to GitHub, open the [demo-angular repository](https://github.com/codecapsules-io/demo-angular), and click **Fork** at the top-right of your screen. Select your GitHub account as the destination.

## Steps

1. Go to the [Code Capsules](https://www.codecapsules.io/) site.
2. Click **Sign Up** in the top-right corner of the screen.
3. Enter your details to create an account, or log in to an existing one.
4. On your first login, click **Go To Personal Team** on the welcome page. Code Capsules gives every account a Personal Team by default. To learn more about Teams, Spaces, and Capsules, see [Teams, Spaces and Capsules](/platform/platform/).
5. If you are signing in again, click the **Spaces** tab instead.
6. Navigate to the **Spaces** tab.
7. Click the yellow `+` icon at the bottom left of the screen to add a new Space.
8. Choose a Team. Use the default personal Team if you are the only person working on this project, or a named Team if you are collaborating with others.
9. Choose your region.
10. Enter a name for the Space that reminds you of the project, for example **customer-api** or **notetaking-app**.
11. Choose a country close to where most of your users will be.
12. Click **Create Space**.
13. Navigate to the Space you created.
14. Click the yellow `+` icon at the bottom left of the screen. A [Capsule](/platform/capsules/what-is-a-capsule/) provides the server for hosting an application on Code Capsules.
15. Choose **Frontend Capsule**.
16. Choose your Team.
17. Choose your Space.
18. Choose your payment plan.
19. Click the GitHub button.
20. Give Code Capsules access to the repository you forked.
21. Choose the forked GitHub repository.
22. Click **Next**.
23. Type `npm run build` in **Build Command**.
24. Type `dist/ng4-complete-guide` in **Build Output Directory**.
25. Click **Create Capsule**. Code Capsules builds your application automatically.
26. Click **View Build Progress** next to the **Building Capsule** message to follow the build.
27. Once your application is live, select the **Deploy** tab.
28. Click the **View build log** link in the **Builds** section to review the build log.
29. Click the **URL** link in the **Details** tab. Your deployed Angular application opens in the browser.

## Related

- [Other frontend deployment guides](/frontend/)
- [Video Guides](/tutorials/video-guides/), if you prefer watching videos to reading text
