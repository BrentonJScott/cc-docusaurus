---
slug: "/frontend/angular"
doc_type: how-to
description: >-
  Deploy an Angular application on Code Capsules with auto-deployments from a
  specified branch on your GitHub repository.
title: "How to Host an Angular Application"
sidebar_label: "Angular"
relates_to:
  - repo: codecapsules-io/demo-angular
    paths:
      - angular.json
      - package.json
      - src/**
---

# How to Host an Angular Application

Deploy an Angular application and learn how to host frontend code on Code Capsules. At the end of the guide, you will have deployed the application and can adapt it to meet your unique needs.

## Prerequisites

- A [Code Capsules](https://www.codecapsules.io/) account and a [GitHub](https://github.com/) account.
- The example application forked to your GitHub account. Sign in to GitHub, open the [demo-angular repository](https://github.com/codecapsules-io/demo-angular), and click **Fork** at the top-right of your screen. Select your GitHub account as the destination.

## Steps

1. Go to the [Code Capsules](https://www.codecapsules.io/) site and click **Sign Up** in the top-right corner of the screen. Enter your details to create an account, or log in to an existing one.
2. On your first login, click **Go To Personal Team** on the welcome page. If you are signing in again, click the **Spaces** tab instead. Code Capsules gives every account a Personal Team by default. A Team is an environment for managing your Spaces and Capsules. To learn more about Teams, Spaces, and Capsules, see [our explanation](/platform/platform/).
3. Navigate to the **Spaces** tab and click the yellow `+` icon at the bottom left of the screen to add a new Space.
4. Choose a Team. Use the default personal Team if you are the only person working on this project, or a named Team if you are collaborating with others. Choose your region, and give the Space a name that reminds you of the project, for example **customer-api** or **notetaking-app**. Choose a country close to where most of your users will be. Then click **Create Space**.
5. Navigate to the Space you created and click the yellow `+` icon at the bottom left of the screen. A [Capsule](/platform/capsules/what-is-a-capsule/) provides the server for hosting an application on Code Capsules. Choose **Frontend Capsule**, your Team, and your Space. Then choose your payment plan.
6. Click the GitHub button and give Code Capsules access to the repository you forked. Choose the forked GitHub repository, then press **Next**.
7. Type `npm run build` in **Build Command** and `dist/ng4-complete-guide` in **Build Output Directory**. Click **Create Capsule**. Code Capsules builds your application automatically.
8. To follow the build, click **View Build Progress** next to the **Building Capsule** message. Once your application is live, select the **Deploy** tab and click the **View build log** link in the **Builds** section.
9. When the build is complete, click the **URL** link in the **Details** tab. Your deployed Angular application opens in the browser.

## Related

- [Other frontend deployment guides](/frontend/)
- [Video Guides](/tutorials/video-guides/), if you prefer watching videos to reading text
