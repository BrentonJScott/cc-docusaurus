# Format report: static-html.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/frontend/static-html.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature / goal source:** the doc's own `## Goal`-equivalent intro plus earlier report `reports/2026-11-25-0828/frontend/format-static-html.md` (Feature: Host a Static HTML Website; Goal: Expect to see capsule building in builds tab). The doc has no `## Goal` section.
- **Format check:** pass

## Content list

1. prerequisite: four cards (account, fork demo-html, Space, GitHub connected), `## Prerequisites`
2. goal: Open the Space, select **New Capsule**, `## Deploy your static HTML site` step 1
3. goal: Capsule Details, Frontend Capsule, Team, Space, step 2
4. goal: Hosting, Static, step 3
5. goal: Plan, Free, step 4
6. goal: Configure, `codecapsules-io/demo-html`, branch `main`, step 5
7. goal: Deploy, empty Build Command, Path to static content `/`, Build & Deploy, step 6
8. goal: Builds tab shows first build in progress or queued, step 7
9. troubleshooting entries (2), `## Troubleshooting`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content | pass | All goal steps are in the steps section; values stated; step 7 reaches the goal. |
| Check 2: Prerequisites | pass | Four linked cards; all four shared pages exist in docs/shared/. |
| Check 3: Links | pass | Shared pages and the configure-git link resolve; no images. |
| Check 4: Format and style | pass | Headings and order match template; steps use bold titles; details blocks well-formed. |

## Tickets

### static-html-1

- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter of `docs/frontend/static-html.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter: every doc must declare its type.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

## Proposed outline

Not needed: the doc passes every check except `doc_type`.
