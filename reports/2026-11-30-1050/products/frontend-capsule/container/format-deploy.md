# Format report: deploy.md

- **Run:** 2026-11-30-1050
- **Doc file:** `docs/products/frontend-capsule/container/deploy.md`
- **Doc type:** how-to (from `doc_type` frontmatter; matches the page, one task to one goal)
- **Template used:** `formats/how_to_format.md` (with `formats/writing_style.md`)
- **Feature and goal:** Deploy a Container Frontend (GOAL: Expect to see capsule building in builds tab). Taken from the run input. `DOCUMENTED_FEATURES.md` is not in the repo.
- **Format check:** fail

## Content list (Check 1)

| # | Instruction | Label | Heading it sits under |
|---|---|---|---|
| 1 | Open your Space | goal | Deploy your container frontend site (step 1) |
| 2 | Select **New Capsule** | goal | Deploy your container frontend site (step 1) |
| 3 | On **Capsule Details**, choose Frontend Capsule, your Team, and Space; Next | goal | Deploy your container frontend site (step 2) |
| 4 | On **Hosting**, select Container; Next | goal | Deploy your container frontend site (step 3) |
| 5 | On **Plan**, select a plan or Custom CPU, memory, replicas; Next | goal | Deploy your container frontend site (step 4) |
| 6 | On **Configure**, select Git Repository and Branch; enter Repo subpath if needed; Next | goal | Deploy your container frontend site (step 5) |
| 7 | On **Deploy**, set Build Command, Path to static content, Capsule Name; Build & Deploy | goal | Deploy your container frontend site (step 6) |
| 8 | On **Builds**, confirm the first build is queued or in progress | goal (last step, states what the reader sees) | Deploy your container frontend site (step 7) |
| 9 | Four cards: account, fork a demo repo, a Space, GitHub connected | prerequisite | Prerequisites (correct location) |
| 10 | Confirm Path to static content matches the build output folder | troubleshooting (required template section, outside steps) | Troubleshooting |
| 11 | Connect GitHub again and grant access to the fork | troubleshooting (required template section, outside steps) | Troubleshooting |

No instruction is labelled `remove`. No `goal` instruction is outside `## Steps`. No `prerequisite` is inside `## Steps`.

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is present and matches a single-goal deploy page. No mixed types. |
| Check 1: Content (How-to goal steps) | pass | Steps 1 to 7 reach the goal. Step 7 says the reader confirms the build is queued or in progress on **Builds**. Description matches the goal. No `## Goal` section exists, as the template requires. |
| Check 2: Prerequisites | pass | All four prerequisites are cards in one `DocCardList` and link to `docs/shared/` pages that exist: `create-an-account.md`, `fork-a-demo-repo.md`, `create-a-space.md`, `connect-github.md`. None is explained on the page. |
| Check 3: Links | pass | All internal links resolve: the four shared pages above, plus `/docs/shared/connect-github` in Troubleshooting. No images. No live-site links. |
| Check 4: Format and style | fail | Rule R29 fails (see below). All other rules pass. |

### Check 4 checklist

Rules come from `how_to_format.md` and `writing_style.md`. Card emoji are not checked, per `FORMAT.MD`.

- R1 (how_to, Built-in pieces only: no custom components, CSS, `style` props, or extra files): pass
- R2 (how_to, Sections: four sections, in order, no others): pass
- R3 (how_to, Title and description; writing_style, Page pieces: `DocCardList` import directly after frontmatter): pass
- R4 (how_to, Title and description: one `#` title): pass
- R5 (how_to, Title and description: one or two sentences under title repeat description and match goal): pass. Two sentences, identical to the description, state the first build in progress on **Deploy** **Builds**.
- R6 (how_to, Title and description: nothing between title and `## Prerequisites`): pass
- R7 (how_to, Prerequisites: one `DocCardList`, one item per prerequisite): pass
- R8 (how_to, Prerequisites: `type` is always `'link'`): pass
- R9 (how_to, Prerequisites: `href` is `/docs/shared/<page>`, never the live site): pass
- R10 (how_to, Prerequisites: `label` is two to four words after the emoji): pass. Word counts: 3, 4, 2, 2.
- R11 (how_to, Prerequisites: `description` is one line): pass
- R12 (how_to, Prerequisites: prerequisites not explained on the guide page): pass
- R13 (how_to, Steps: heading is `## <Verb> your <Thing>`): pass. `## Deploy your container frontend site`.
- R14 (how_to, Steps: steps are one numbered list directly under the heading): pass
- R15 (how_to, Steps; writing_style, Page pieces: bold title alone on first line, description indented, no "Step N:"): pass
- R16 (how_to, Steps: description is one to three short sentences, or a bulleted list for several values): pass. Longest is step 5 at three sentences.
- R17 (how_to, Steps: only actions needed for the goal): pass
- R18 (how_to, Steps: one action or one screen per step; named screens in bold): pass
- R19 (how_to, Steps: no images, tips, or admonitions): pass
- R20 (how_to, Steps: last step ends with the reader seeing the goal): pass
- R21 (how_to, Troubleshooting: at least one entry): pass. Two entries.
- R22 (how_to, Troubleshooting: each entry is one `<details>` block with a one-line `<summary>`): pass
- R23 (how_to, Troubleshooting: body is one or two sentences, cause then fix): pass
- R24 (how_to, Troubleshooting: blank line after `</summary>` and before `</details>`): pass
- R25 (writing_style, Every doc: frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`): pass
- R26 (writing_style, Every doc: shared prerequisite pages are linked from `docs/shared/`, steps not repeated): pass
- R27 (writing_style, Words: address the reader as "you"; steps in the imperative): pass
- R28 (writing_style, Words: no "simply," "just," or "easy"): pass. Text absent.
- R29 (writing_style, Words: "Put UI labels in bold, exactly as they appear on screen"): **fail.** Troubleshooting entry 2 summary reads `The Git Repository dropdown is empty`. "Git Repository" is the UI label that Step 5 bolds as **Git Repository**, but it is not bold here.
- R30 (writing_style, Words: values the reader types or selects in code format): pass. No typed value is given. Selected options are bold UI labels.
- R31 (writing_style, Words: name UI controls by what they say or do): pass
- R32 (writing_style, Words: don't name UI frameworks): pass
- R33 (writing_style, Links and images: internal links use the docs path; link text names the destination, not "here"): pass. Link text is "Configure Git for Code Capsules".
- R34 (writing_style, Links and images: no screenshots or other images): pass

## Tickets

### deploy-1
- **Type:** Format fix
- **Title:** Bold the UI label in the Git Repository troubleshooting summary
- **Problem:** Troubleshooting, entry 2, reads `<summary>The Git Repository dropdown is empty</summary>`. The UI label "Git Repository" is not bold.
- **Rule:** `writing_style.md`, Words: "Put UI labels in bold, exactly as they appear on screen." (Check 4, R29)
- **Change:** In the `<summary>` for "The Git Repository dropdown is empty", bold the label so it reads `The **Git Repository** dropdown is empty`. Keep the rest of the symptom text as it is. Check that the bold renders inside `<summary>` in the built site. If it does not, use the same bold markup the rest of the page uses and report it on the ticket.
- **Done when:** The rendered troubleshooting entry shows **Git Repository** in bold, the summary is still one line, and `R29` passes on a re-run of the check.

## Proposed outline

1. `# Host Your Frontend With Container Hosting`
2. One description sentence pair (same text as the frontmatter `description`).
3. `## Prerequisites`: one `DocCardList` with four cards (`/docs/shared/create-an-account`, `/docs/shared/fork-a-demo-repo`, `/docs/shared/create-a-space`, `/docs/shared/connect-github`). No change needed.
4. `## Deploy your container frontend site`: steps 1 to 7 as listed in the content list. Step 7 ends with the build queued or in progress on **Builds**. No change needed.
5. `## Troubleshooting`: two `<details>` entries. Entry 2 summary gets the bold **Git Repository** label (deploy-1). No other change needed.
