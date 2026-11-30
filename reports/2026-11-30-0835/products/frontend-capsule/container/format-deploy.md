# Format report: deploy.md (Container frontend)

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/frontend-capsule/container/deploy.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature / goal source:** the doc's own intro (no `## Goal` section) plus `reports/2026-11-25-0828/products/frontend-capsule/container/format-deploy.md` (Feature: Deploy a Container Frontend; Goal: Expect to see capsule building in builds tab).
- **Format check:** fail

## Content list

1. prerequisite: Code Capsules account card, `## Prerequisites`
2. prerequisite: A Space card, `## Prerequisites`
3. prerequisite: GitHub connected card, `## Prerequisites`
4. prerequisite/remove: Build settings card linking to the framework guides index (an Explanation, not a shared page), `## Prerequisites`
5. goal: Open the Space, select **New Capsule**, step 1
6. goal: Capsule Details, Frontend Capsule, Team, Space, step 2
7. goal: Hosting, select Container, step 3
8. goal (unclear value): On **Plan**, select "a plan or **Custom** CPU, memory, and replicas", step 4
9. goal (unclear value): Configure, "a **Git Repository** and **Branch**", optional Repo subpath, step 5
10. goal (unclear value): Deploy, Build Command, Path to static content, Capsule Name, Build & Deploy, step 6
11. goal: Builds tab shows the first build queued or in progress, step 7
12. remove (weak): "Changes did not save" entry mentions **Save**, which the wizard does not have, `## Troubleshooting`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content | fail | Goal values are not stated exactly: plan, repository, branch, build command and output folder are all left to the reader. |
| Check 2: Prerequisites | fail | No prerequisite for the repository to deploy; Build settings card links to a non-shared Explanation page. All three shared pages exist. |
| Check 3: Links | pass | All internal links resolve (shared pages, frontend-capsule/deploy); no images. |
| Check 4: Format and style | fail | Step 4 offers alternatives and the Build Command is not given at all; "Changes did not save" entry does not describe a wizard symptom. |

## Tickets

### container-deploy-1

- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to`.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### container-deploy-2

- **Type:** Format fix
- **Title:** State the exact plan, repository, branch and build values.
- **Problem:** Step 4 says "select a plan or **Custom** CPU, memory, and replicas"; step 5 says "select a **Git Repository** and **Branch**"; step 6 says "set **Build Command**" with no value and "for example `dist`".
- **Rule:** `how_to_format.md`, Steps: "Every value the goal depends on must be stated exactly... Don't write 'your plan' or 'such as `master`'." `FORMAT.MD`, Check 1: a value the goal depends on is missing or unclear.
- **Change:** Pick one demo repository (for example a forked `codecapsules-io/demo-html` or another static demo) and one path, then write exact values in steps 4 to 6: the plan, the repository and branch, the Build Command, and the Path to static content. Remove "or" alternatives and "for example" wording. Name the exact Build Command (step 6 currently gives none).
- **Done when:** Steps 4 to 6 contain no alternatives or "your/for example" values and a reader can reach the Builds tab without guessing.

### container-deploy-3

- **Type:** Move to prerequisites
- **Title:** Replace the Build settings card and add a repository prerequisite.
- **Problem:** The card `📋 Build settings` links to `/docs/products/frontend-capsule/deploy`, an Explanation page. The guide also needs a repository to deploy but lists none.
- **Rule:** `how_to_format.md`, Prerequisites: each card links to a shared page in `docs/shared/`; Check 2: every prerequisite is listed.
- **Change:** Remove the Build settings card (the values move into the steps). Add `🍴 Fork a demo repo` linking to the existing `/docs/shared/fork-a-demo-repo` for the repository chosen in container-deploy-2.
- **Done when:** Prerequisites has only cards that link to docs/shared/ pages, including the repository card.

### container-deploy-4

- **Type:** Remove content
- **Title:** Replace the "Changes did not save" troubleshooting entry.
- **Problem:** The entry says "Refresh the Capsule page and confirm you clicked **Save** on the correct section." but the wizard has no save step.
- **Rule:** `how_to_format.md`, Troubleshooting: the summary is a symptom the reader sees while following the steps.
- **Change:** Delete it, or replace it with a symptom from the steps (for example the Git Repository dropdown is empty, linking `/docs/shared/configure-git-for-code-capsules`).
- **Done when:** Every troubleshooting entry matches a step in the guide.

## Proposed outline

```md
# Host Your Frontend With Container Hosting

<Repeat description.>

## Prerequisites
<DocCardList: 👤 account, 📦 Space, 🔌 GitHub connected, 🍴 fork demo repo (all docs/shared/)>

## Deploy your container frontend site
1. **Open the capsule wizard** - Space, New Capsule
2. **Choose capsule details** - Frontend Capsule, Team, Space, Next
3. **Choose container hosting** - Hosting, Container, Next
4. **Choose a plan** - one named plan, Next
5. **Connect the repository** - one named repo and branch, Next
6. **Set build settings** - exact Build Command and Path to static content, Build & Deploy
7. **Check the build** - Builds tab shows the first build queued or in progress

## Troubleshooting
<details> blank page: Path to static content </details>
<details> empty Git Repository dropdown </details>
```
