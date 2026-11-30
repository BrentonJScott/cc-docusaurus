# Code check: Host Your Static HTML Website

- **Run timestamp:** 2026-11-30 11:21
- **Doc file:** `docs/frontend/static-html.md`
- **Doc type:** how-to
- **Feature and goal (`DOCUMENTED_FEATURES.MD`):** Host a Static HTML Website. GOAL: Expect to see capsule building in builds tab.
- **Viewpoint:** A user testing in a browser, following the doc step by step. Evidence is what the user sees on screen, not code.
- **Note:** `CODE_COMPARE.md` asks for file and line evidence. This report leaves those out at the request of the reviewer, who asked for UI-only findings.
- **Code check: fail**

## What the user should see at each step

- **Capsule Details:** Heading "Capsule Details". A "Choose a Capsule" dropdown with the placeholder "Search/Select a Capsule Type". "Choose a Team", then "Choose a Space" once a team is picked. A **Next** button and a **Cancel** link.
- **Hosting:** Heading "Frontend". A "Hosting" card with two options. One is **Static**, which is greyed out if the cluster cannot host static sites. When free hosting is available, Static shows "from $0". **Next** button.
- **Plan:** The Static options show **Free** only when the free tier is on for the cluster. Free shows "X of Y used". If all free capsules are used, Free is shown but cannot be chosen, with the message "You're using all Y of your free capsules." **Next** button.
- **Configure:** Heading "Connect a Git Repository". A repository picker, an "or" divider and a button to connect another repo. If the account has no repos, the picker does not appear; the user sees "You have not connected any repositories to Code Capsules yet." Then "Select a Branch to deploy from" with a branch picker. Then "Repo subpath", with a "/" in front of the box and the placeholder "Path to project". **Next** and **Back** buttons.
- **Deploy:** Heading "Build & Deploy", with the text "Let the builder know how to build your application." A **Build Command** box with a "$" in front and the placeholder "example... npm run build". A **Path to static content** box with a "/" in front and the placeholder "example... dist". A **Capsule Name** box, pre-filled with the repo name. For a free capsule, the page shows "Your site will be at [address]", or "[address] is already taken. Try another name." A **Create Capsule** button. A **Back** link.
- **After creating:** The user goes to the capsule's details page. Whether a Deploy tab with a Builds section appears there could not be confirmed from the wizard.

## Claims list

Each claim is labelled `match`, `mismatch`, `outdated` or `not found`. "Not found" means the wizard does not show it, or the check needs the app outside the wizard.

### Prerequisites
1. The links to the account, demo, space and GitHub pages all open their doc pages: `match`
2. "Sign up and open your Personal Team": `not found`. The wizard does not show "Personal Team". Check on the sign-up and team pages.
3. Fork `codecapsules-io/demo-html`: `not found`. Check on GitHub.

### Step 1: Open the capsule wizard
4. "New Capsule": `match` on the wizard page. The button that opens it from the Space page: `not found`.

### Step 2: Capsule Details
5. "Capsule Details" heading: `match`
6. "Frontend Capsule": `not found`. The user sees a list under "Choose a Capsule". Check the name of the Frontend entry in the list.
7. "your Team": `match`, under "Choose a Team"
8. "your Space": `match`, under "Choose a Space" after a team is picked
9. **Next**: `match`

### Step 3: Hosting
10. "Hosting" card: `match`
11. **Static**: `match`
12. **Next**: `match`, and the next page is Plan

### Step 4: Plan
13. **Free**: `match`, only when free hosting is on and not used up. The doc does not say what to do if Free is greyed out. See observation A.
14. **Next**: `match`, and the next page is Configure

### Step 5: Configure
15. "Configure" step name in the breadcrumb: `match`
16. "Git Repository" dropdown label: `not found`. The user sees the heading "Connect a Git Repository" and a repository picker with no "Git Repository" label. Check the label in the browser.
17. Repository `codecapsules-io/demo-html`: `not found`. The user chooses this in the picker, so it depends on the user's GitHub account.
18. Branch `main`: `match`. `main` is selected automatically. Observation B covers the exception.
19. **Next**: `match`, and the next page is Deploy

### Step 6: Deploy
20. **Build Command**, left empty: `match`. The help text says a build command is only needed when the app is not static HTML.
21. **Path to static content**: `match`
22. Entering `/` in **Path to static content**: `not found` as a checkable value. The user sees a "/" already in front of the box. Typing "/" would show "/" followed by "/". Verify what the user should type.
23. Click **Build & Deploy**: `mismatch`. The button on screen says **Create Capsule**. "Build & Deploy" is only the heading above the fields.

### Step 7: Check the build
24. "Deploy tab", "Builds" section, first build "in progress or queued": `not found`. The user lands on the capsule details page after creating. Check there.

### Troubleshooting
25. "The Git Repository dropdown is empty": `mismatch`. The user does not see an empty dropdown. The repository picker is hidden and "You have not connected any repositories to Code Capsules yet." appears in its place.
26. Link to connect GitHub: `match`, the page opens.
27. "The site loads but index.html is not found": `match`. The user sees "The capsule will build the project at the root of the repo by default", which matches the doc's description of the root folder.
28. "Set Path to static content to `/`, leave Build Command empty": same as claim 22, `not found` as a checkable value.

### Observations (not failures)
- **A.** On Plan, if all free capsules are used, the user sees Free greyed out with "You're using all Y of your free capsules." The doc does not mention this. Consider a note on what to do.
- **B.** Branch `main` is selected automatically unless the repo has a branch named `deploy`, `prod`, `production` or `primary`. In that case the user sees that branch selected instead, so the doc should say to check the branch picker.

## Tickets

### static-html-code-1
- **Type:** Fix mismatch
- **Title:** Change the final button label in step 6 to "Create Capsule."
- **Problem:** Step 6: "Click **Build & Deploy**."
- **Evidence:** On the Deploy page the user sees a heading "Build & Deploy" and, at the bottom, a button labelled **Create Capsule**.
- **Change:** In step 6, change "Click **Build & Deploy**." to "Click **Create Capsule**."
- **Done when:** A reviewer on the Deploy page sees the button text the doc names.

### static-html-code-2
- **Type:** Fix mismatch
- **Title:** Correct the troubleshooting heading and text for an empty repository list.
- **Problem:** Troubleshooting heading "The Git Repository dropdown is empty", with the body "You have not connected GitHub, or the fork is missing from the granted repositories."
- **Evidence:** With no connected repos, the user does not see a dropdown. The Configure page shows "You have not connected any repositories to Code Capsules yet." in its place.
- **Change:** Change the heading to "The Configure page says 'You have not connected any repositories to Code Capsules yet.'" Keep the cause and the connect-GitHub link. Say that no dropdown appears.
- **Done when:** A reviewer with no connected repos sees the message named in the heading, and the body matches what they see.

### static-html-code-3
- **Type:** Verify claim
- **Title:** Confirm what to type in "Path to static content" for the repo root.
- **Problem:** Step 6: "set **Path to static content** to `/`". The troubleshooting section repeats this.
- **Evidence:** The user sees a "/" in front of the box and the placeholder "example... dist". Typing "/" may show "/" followed by "/".
- **Change:** Confirm what the field should hold for the repo root: "/", empty, or ".". Then update the doc's value and both mentions to match.
- **Done when:** A reviewer deploys the demo repo with the documented value and the site loads.

### static-html-code-4
- **Type:** Verify claim
- **Title:** Confirm the "Git Repository" label on the Configure page.
- **Problem:** Step 5: "select the **Git Repository** `codecapsules-io/demo-html`".
- **Evidence:** The user sees the heading "Connect a Git Repository" and a repository picker. No "Git Repository" label was seen in the wizard.
- **Change:** Check the label in the browser. Update the doc to match what the user sees.
- **Done when:** A reviewer on the Configure page sees the label the doc names.

### static-html-code-5
- **Type:** Verify claim
- **Title:** Confirm the name "Frontend Capsule" in the capsule list.
- **Problem:** Step 2: "choose **Frontend Capsule**".
- **Evidence:** The user sees a "Choose a Capsule" list. The Frontend entry's name was not checked in the browser.
- **Change:** Check the name in the list. Update the doc if it differs.
- **Done when:** A reviewer sees the same name in the list.

### static-html-code-6
- **Type:** Verify claim
- **Title:** Confirm the New Capsule button on the Space page.
- **Problem:** Step 1: "Open the Space for this app and select **New Capsule**."
- **Evidence:** The "New Capsule" heading appears in the wizard. The button on the Space page was not checked in the browser.
- **Change:** Check the button label on the Space page. Update step 1 if needed.
- **Done when:** A reviewer finds the button on the Space page with the label the doc names.

### static-html-code-7
- **Type:** Verify claim
- **Title:** Confirm the Deploy tab and Builds section after creation.
- **Problem:** Step 7 and the intro: "the first build is in progress on the **Deploy** tab **Builds** section."
- **Evidence:** After creating, the user lands on the capsule details page. Whether it has a Deploy tab with a Builds section was not confirmed from the wizard.
- **Change:** Confirm the tab names and where Builds appears. Update the intro and step 7 to match.
- **Done when:** A reviewer creates the capsule and sees a Deploy tab with a Builds section, as the doc says.

### static-html-code-8
- **Type:** Verify claim
- **Title:** Confirm the account and team prerequisites.
- **Problem:** Prerequisites: "Sign up and open your **Personal Team**", and "Fork `codecapsules-io/demo-html`".
- **Evidence:** "Personal Team" and the demo repo name are not shown in the wizard.
- **Change:** Confirm these on the sign-up flow and on GitHub. Update the prerequisites if the names differ.
- **Done when:** A reviewer completes the prerequisites with the doc and sees the same names.
