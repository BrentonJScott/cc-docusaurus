# Format report: create-a-space

- **Run timestamp:** 2026-11-30-0924
- **Doc file:** `docs/shared/create-a-space.md`
- **Doc type:** How-to guide (frontmatter `doc_type: how-to`, matches the page)
- **Template used:** `formats/how_to_format.md`
- **Feature:** Create a Space (from the doc's title; this docs site has no `DOCUMENTED_FEATURES.md` entry for this doc)
- **Goal:** Create a Space to deploy your capsules into. (from the doc's `description`)
- **Format check: pass**

## Content list

| # | Instruction | Label | Current heading |
|---|---|---|---|
| 1 | Have a Code Capsules account ("Sign up and open your Personal Team"), linked to `/docs/shared/create-an-account` | prerequisite | `## Prerequisites` |
| 2 | "On your Personal Team dashboard, create a new Space." | goal | `## Create your Space` |
| 3 | "Enter a name for the Space and save it. The Space opens, ready for capsules." | goal | `## Create your Space` |
| 4 | "You must be on your Team's dashboard. Open your **Personal Team** and try again." (fix for "You can't find where to create a Space") | troubleshooting entry | `## Troubleshooting` |

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is present and the page walks through one task to one goal. |
| Check 1: Content | pass | Both goal steps are in the steps section, the only prerequisite is in `## Prerequisites`, and the last step ends with the Space open. |
| Check 2: Prerequisites | pass | The account prerequisite is one card linking to the shared page `/docs/shared/create-an-account`, which exists. |
| Check 3: Links | pass | `/docs/shared/create-an-account` matches the slug `/shared/create-an-account` in `docs/shared/create-an-account.md`. The doc has no images. |
| Check 4: Format and style | pass | Sections and order match the template and no **must** rule is broken. Two non-**must** template rules are broken; see ticket `create-a-space-1`. |

## Tickets

### create-a-space-1
- **Type:** Format fix
- **Title:** Bold the Personal Team screen name and match the title to the frontmatter.
- **Problem:**
  - Under `## Create your Space`, step 1 reads "On your Personal Team dashboard, create a new Space." "Personal Team" is a visible screen name (the doc's own troubleshooting entry and `docs/shared/create-an-account.md` both bold it as **Personal Team**), but it isn't bold here.
  - The frontmatter `title` is "How to Create a Space" but the `#` title is "Create a Space".
- **Rule:**
  - `how_to_format.md`, Steps: "If the step happens on a page or screen with a visible name, name it in bold." `writing_style.md`, Words: "Put UI labels in bold, exactly as they appear on screen."
  - `how_to_format.md`, Template: the frontmatter `title` and the `#` title use the same `<Title>`.
- **Change:**
  - [ ] In step 1, change "On your Personal Team dashboard" to "On your **Personal Team** dashboard".
  - [ ] Make the frontmatter `title` and the `#` title the same text, for example both "Create a Space".
- **Done when:** step 1 shows **Personal Team** in bold, and the frontmatter `title` matches the `#` title exactly.

## Proposed outline

Not applicable: the doc passed the format check.
