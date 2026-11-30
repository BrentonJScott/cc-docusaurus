# Format report: deploy.md

- **Run:** 2026-11-30-0900
- **Doc file:** `docs/products/frontend-capsule/container/deploy.md`
- **Doc type:** How-to guide (`doc_type: how-to`)
- **Template:** `formats/how_to_format.md`
- **Feature and goal:** Deploy a Container Frontend Capsule (GOAL: the first build is in progress on the Deploy tab Builds section; taken from the doc's description)
- **Format check:** fail

## Content list

1. prerequisite: Code Capsules account, `## Prerequisites`
2. prerequisite: Fork demo-html, `## Prerequisites`
3. prerequisite: A Space, `## Prerequisites`
4. prerequisite: GitHub connected, `## Prerequisites`
5. goal: Open the capsule wizard, `## Deploy your container frontend site` (step 1)
6. goal: Choose Frontend Capsule, Team, Space, step 2
7. goal: Choose Container hosting, step 3
8. goal: Choose a plan ("a plan or **Custom** CPU, memory, and replicas"), step 4
9. goal: Select repo `codecapsules-io/demo-html`, branch `main`, step 5
10. goal: Set build settings and click Build & Deploy, step 6
11. goal: Check the build, step 7
12. troubleshooting: blank page; empty Git Repository dropdown, `## Troubleshooting`

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` matches the page. |
| Check 1: Content | fail | Step 4 does not state the plan (see container-1). Goal and last step are otherwise fine. |
| Check 2: Prerequisites | pass | All four prerequisites are cards linking to existing shared pages. |
| Check 3: Links | pass | All `/docs/shared/*` links exist (`create-an-account`, `fork-a-demo-repo`, `create-a-space`, `connect-github`). |
| Check 4: Format and style | fail | Step 4 breaks the exact-values rule; headings and structure otherwise match. |

## Tickets

### container-1
- **Type:** Format fix
- **Title:** State the exact plan in step 4
- **Problem:** Step 4, **Choose a plan**: "On **Plan**, select a plan or **Custom** CPU, memory, and replicas." It offers alternatives and names no plan.
- **Rule:** `how_to_format.md`, Steps: "Every value the goal depends on must be stated exactly: plan ... Don't write 'your plan'"; FORMAT.MD Check 1: a value the goal depends on is missing or unclear.
- **Change:**
  - [ ] Replace step 4 text with one specific plan, for example "On **Plan**, select the `<exact plan name>` plan. Click **Next**." Remove the Custom option.
- **Done when:** Step 4 names one exact plan and offers no alternative.

## Proposed outline

- Frontmatter (`doc_type: how-to`), `DocCardList` import, `# Host Your Frontend With Container Hosting`, one or two sentences matching the description
- `## Prerequisites`: 4 cards (account, fork demo-html, Space, GitHub connected)
- `## Deploy your container frontend site`: 1 Open the capsule wizard; 2 Choose capsule details; 3 Choose container hosting; 4 Choose a plan (one exact plan); 5 Connect the repository; 6 Set build settings; 7 Check the build
- `## Troubleshooting`: blank page; empty Git Repository dropdown
