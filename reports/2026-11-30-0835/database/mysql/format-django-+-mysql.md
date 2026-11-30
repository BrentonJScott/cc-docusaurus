# Format report: django-+-mysql.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/database/mysql/django-+-mysql.md`
- **Doc type:** How-to guide (not declared in frontmatter)
- **Template:** `formats/how_to_format.md`
- **Feature and goal source:** the doc's intro and the earlier report `reports/2026-11-25-0828/database/mysql/format-django-+-mysql.md`. Feature: Host Django with MySQL. Goal: Expect to Deploy a Django app with a MySQL database (demo app loads at the capsule public URL).
- **Format check:** fail

## Content list

1. **prerequisite** - Cards: account, fork `django-demo`, Space, GitHub connected (`configure-git-for-code-capsules`) - `## Prerequisites`
2. **goal** - New Capsule, **Capsule Details**: Data Capsule, MySQL Database Cluster, Team, Space - `## Deploy your Django MySQL app` (step 1)
3. **goal** - **Create Capsule** (MySQL) - step 2
4. **goal** - New Capsule, **Capsule Details**: Backend Capsule, Team, Space - step 3
5. **goal** - **Plan**: **Basic** - step 4
6. **goal** - **Configure**: `codecapsules-io/django-demo`, `main`, Run Command blank - step 5
7. **goal** - **Create Capsule** (Backend) - step 6
8. **goal** - Wait for build in **Builds** - step 7
9. **goal** - **Config** tab, Data capsules, add `DATABASE_URL`, **Save** - step 8
10. **goal** - Open public URL; demo loads - step 9
11. Troubleshooting entry (1) - `## Troubleshooting`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | fail | Step 1 never names a MySQL plan or says **Next**; step 7 does not say what the reader sees. Steps 1 and 3 bundle two screens. |
| Check 2: Prerequisites | pass | Four cards, each linking an existing `docs/shared/` page. |
| Check 3: Links | pass | All four shared targets exist. No images. |
| Check 4: Format and style | fail | Generic troubleshooting symptom; steps not one screen each. |

## Tickets

### django-+-mysql-1

- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** Frontmatter contains `doc_type: how-to`.

### django-+-mysql-2

- **Type:** Format fix
- **Title:** Fix step values and one-screen-per-step layout.
- **Problem:** Step 1 "Start the MySQL capsule" covers opening the wizard and **Capsule Details**, and step 3 does the same for the Backend capsule. No MySQL plan or **Next** is given between steps 1 and 2. Step 5 names the screen **Configure** while sibling guides use **Source Code** and **Build and Deploy Settings**. Step 7 "Wait for the build" ends with "The first build runs when the capsule is created." and no visible result.
- **Rule:** `how_to_format.md`, Steps: one step per wizard screen, screen name in bold, every value stated exactly, last step ends with the goal.
- **Change:**
  - [ ] Split steps 1 and 3 into "Start the capsule" and "Choose the capsule type, Team, and Space" (each opening "On **Capsule Details**, ...", ending "Click **Next**").
  - [ ] Add the exact MySQL plan on its **Plan** screen before **Create Capsule**.
  - [ ] Confirm the screen names in step 5 against the live wizard and split repository/branch from Run Command if they are separate screens.
  - [ ] Make step 7 state what the reader sees (build in progress, then finished).
- **Done when:** Each step maps to one screen, all plans, repo, branch and Run Command are stated, and step 7 states its visible result.

### django-+-mysql-3

- **Type:** Format fix
- **Title:** Replace the generic troubleshooting entry with a real symptom.
- **Problem:** `<summary>The UI does not match these steps</summary>` with body "Confirm you are signed in to the correct Team and Space, then run through the steps again from the start." is not a symptom with a cause and fix.
- **Rule:** `how_to_format.md`, Troubleshooting: summary is the symptom as the reader sees it; body is the cause then the fix.
- **Change:** Replace with specific entries, for example the Django app failing to load because `DATABASE_URL` is missing, or the **Repository** dropdown not listing `django-demo` (cause and fix for each).
- **Done when:** Each entry names a symptom, a cause and a fix.

## Proposed outline

- Frontmatter: add `doc_type: how-to`
- `# Host Your Django MySQL Application` plus description sentence
- `## Prerequisites`: cards for account, fork `django-demo`, Space, GitHub connected
- `## Deploy your Django MySQL app`:
  1. Start the MySQL capsule
  2. Choose the MySQL capsule type, Team, and Space (**Capsule Details**)
  3. Choose the MySQL plan (**Plan**: exact value), create the capsule
  4. Start the Backend capsule
  5. Choose the capsule type, Team, and Space
  6. Choose the plan (**Basic**)
  7. Connect the repository (`codecapsules-io/django-demo`, `main`)
  8. Set the run command (blank), create the capsule
  9. Check the build
  10. Connect the capsules (`DATABASE_URL`)
  11. Open the application (demo loads)
- `## Troubleshooting`: symptom entries with cause and fix
