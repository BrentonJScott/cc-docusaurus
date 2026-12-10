---
slug: "/platform/capsules/add-a-capsule"
title: "Add a Capsule"
description: "Add a Capsule on Code Capsules by choosing its type, team, space, plan, repository, branch, and settings."
doc_type: how-to
relates_to:
  - repo: BrentonJScott/codecaps-site
    paths:
      - src/app/features-legacy/create-content/**
---

# Add a Capsule

Add a Capsule on Code Capsules by choosing its type, team, space, plan, repository, branch, and settings.

## Prerequisites

- You are signed in to Code Capsules.
- The app you want to deploy is in a repository with a supported version control provider.

## Steps

1. **Select the + button**

   Select the yellow **+** button in the bottom-left corner of the dashboard.

2. **Select New Capsule**

   Select **New Capsule**.

   ![Create a Capsule](/gitbook-assets/platform/add-capsule.png)

3. **Choose the type, team, and space**

   Choose the **Capsule Type**, **Team**, and **Space**.

4. **Select Next**

   Select **Next** to confirm.

   ![Enter Capsule Details](/gitbook-assets/platform/platform/capsules/capsule-details.jpg)

5. **Choose a plan**

   Choose a plan from the list. To set your own resources, select **Custom** instead.

   ![Choose Capsule Plan](/gitbook-assets/platform/platform/billing/capsule-plan-1.png)

6. **Select Next**

   Select **Next** to confirm the plan.

7. **Select the repository**

   Code Capsules needs permission to access the repository you want to use. Select the repository from the dropdown. If you haven't yet linked your Code Capsules account to a version control provider, select **Configure Git for Code Capsules** and follow the prompts.

8. **Select the branch**

   Select the branch to deploy from.

9. **Select the folder**

   Select the folder the Capsule builds from, or leave this field blank to build from the root of the branch.

   ![Connect a Repository](/gitbook-assets/platform/platform/capsules/connect-a-repo.png)

10. **Enter the Capsule-specific settings**

    The settings depend on the type of Capsule you're creating. For example, a Frontend Capsule needs a build command, the path to the project's static files, and a name.

    ![Capsule-Specific Settings](/gitbook-assets/platform/platform/capsules/capsule-specific-settings.png)

11. **Select Create Capsule**

    Select **Create Capsule** to complete the setup.
