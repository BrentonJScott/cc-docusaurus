# Format report: docs/products/docker-capsule/image/updates.md

## Header
- Run timestamp: 2026-11-30-1133
- Doc file: docs/products/docker-capsule/image/updates.md
- Doc type: how-to (decided in Step 1; the page also mixes in explanation and a second how-to task, see updates-2)
- Template used: formats/how_to_format.md (plus formats/writing_style.md)
- Feature and goal: Keep a Deployed Docker Image Up to Date (GOAL: Expect the new image version to be pulled and running after a deploy)
- Format check: fail

## Scope notes
- The feature goal was supplied by the caller. DOCUMENTED_FEATURES.md was not read.
- reports/ and open pull requests were not checked, as instructed. Shared-page tickets below may duplicate tickets already raised in an earlier run.
- Links were matched by file path under docs/, not by frontmatter slug.

## Step 1: Doc type
- `doc_type` is missing from the frontmatter (lines 1-8). See updates-1.
- The page mixes types: How-to steps (lines 29-45, 57-66, 69-75), explanation (lines 47-51, 53-55), and a second how-to task (`## Change the image`). Result: fail. See updates-2.

## Content list (Check 1, How-to labels)
Under the title, before any heading:
1. [remove] L14: "When your Docker Capsule is deployed from an existing image, Code Capsules pulls your image and runs it. There is no Dockerfile build on Code Capsules. This page covers how image deploys work and how to deploy a new version."
2. [remove] L16: "For deploy history, logs, and rollback, see Deployments."

Under `## Prerequisites`:
3. [prerequisite] L22: Code Capsules account (card to /docs/shared/create-an-account)
4. [prerequisite] L23: A Space (card to /docs/shared/create-a-space)
5. [prerequisite] L24: Docker Capsule (card to /products/docker-capsule/git/deploy)

Under `## Update your Docker image`:
6. [goal] L31-33: "Pull a new version": On **Deploy**, click **Pull & Deploy**.
7. [remove] L35-37: "Change the image reference": Edit **Capsule Source**.
8. [goal] L39-41: "Read the deployed digest": compare **Deployed digest** with the registry.
9. [remove] L43-45: "Roll back if needed": use Deployments history. This is the last step and does not show the goal.

Under `## How image deploys work`:
10. [remove] L49: "Each deploy pulls the image, records Deployed digest, and runs the capsule on success."
11. [remove] L51: "Each pull appears in the Builds tab as an Image import, with its own log."

Under `## Image source`:
12. [remove] L55: Capsule Source shows the Image and Deployed digest; "Not deployed yet" before the first deploy.

Under `## Deploy a newer version`:
13. [remove] L59: "Each deploy runs the exact version of the image that was pulled. Publishing a new image to the same tag does not update your capsule automatically, and auto-deploy is not available for image deploys."
14. [goal] L61-64, outside `## Steps`: "To deploy the latest version of your tag: 1. Open the Deploy tab. 2. Click Pull & Deploy, then confirm."
15. [goal] L66, outside `## Steps`: "If the tag now points to a newer version of the image, that version is deployed."

Under `## Change the image`:
16. [remove] L71-73: Click Edit, enter a new Image reference, Click Save, then confirm. This is a separate task.
17. [remove] L75: "Saving a different image starts a new deploy. To build from a Git repository instead, create a new Docker Capsule..."

Under `## Troubleshooting` (required section, not labelled):
18. Entry "Image deploy fails" (L80-84)
19. Entry "Newer image not deployed" (L87-91)
20. Entry "The image deploys but the app does not respond" (L94-98)

## Check results
| Check | Applies to How-to | Status | Reason |
|---|---|---|---|
| Step 1: Doc type | yes | fail | `doc_type` missing (L1-8); page mixes types |
| Check 1: Content | yes | fail | Goal steps outside `## Steps` (items 14-15); remove items inside `## Steps` (items 7, 9); last step (L43-45) does not show the goal |
| Check 2: Prerequisites | yes | fail | L24 links to /products/docker-capsule/git/deploy, not a page in docs/shared/; the two docs/shared/ links do not resolve (see Check 3) |
| Check 3: Links | yes | fail | /docs/shared/create-an-account (L22) and /docs/shared/create-a-space (L23) point to pages that do not exist: docs/shared/ is missing. The other internal links resolve: docs/products/docker-capsule/image/deploy.md, deployments.md, logs.md, container-requirements.md, git/deploy.md. No images. |
| Check 4: Format and style | yes | fail | See rule checklist below |

## Check 4 rule checklist
Rules from how_to_format.md and writing_style.md.

- R1: pass. Only DocCardList and `<details>` are used. No custom components, CSS, or inline style.
- R2: fail. "A How-to guide must have these sections, in this order, and no others." Extra sections: `## How image deploys work` (L47), `## Image source` (L53), `## Deploy a newer version` (L57), `## Change the image` (L69).
- R3: pass. L10 `import DocCardList from '@theme/DocCardList';` directly after frontmatter.
- R4: pass. One `#` title at L12.
- R5: fail. "One or two sentences directly under the title that repeat the description and say what the reader will see at the end." L14 and L16 total four sentences, and they do not repeat the description.
- R6: pass. Nothing between the title and Prerequisites is an image, tip, or admonition.
- R7: pass. One `<DocCardList>` at L20-26.
- R8: pass. All items use `type: 'link'`.
- R9: fail. "href: the shared page ... link them as /docs/shared/<page>." L24 href is '/products/docker-capsule/git/deploy'. L22-23 use /docs/shared/ but the targets are missing (Check 3).
- R10: pass. Labels are one emoji plus 2-3 words: '👤 Code Capsules account', '📦 A Space', '🛠️ Docker Capsule'.
- R11: pass. Emojis match the table in writing_style.md (👤, 📦, 🛠️).
- R12: pass. Each description is one line.
- R13: pass. No prerequisite is explained on the page.
- R14: pass. L29 `## Update your Docker image` matches `## <Verb> your <Thing>`.
- R15: pass. One numbered list directly under the heading (L31-45).
- R16: pass. Each step has a bold title alone on its first line.
- R17: pass. No "Step N:" labels.
- R18: pass. Each step description is one sentence.
- R19: fail. "Steps contain only the actions needed to reach the goal." L35-37 (Edit Capsule Source) and L43-45 (roll back) are not needed for the goal.
- R20: pass. No images, tips, or admonitions in steps.
- R21: fail. "The last step must end with the reader seeing the goal." L43-45: "Use Deployments history to redeploy a previous import." does not show the new version running.
- R22: pass. Troubleshooting has three entries.
- R23: pass. Each entry is a `<details>` block with a one-line `<summary>`.
- R24: fail. "Body: one or two sentences." L82 has four sentences. L89 has three.
- R25: pass. Blank lines after `</summary>` and before `</details>` at L80-84, L87-91, L94-98.
- R26: pass. Frontmatter has slug, title, description, sidebar_label, doc_version: drift.
- R27: fail (writing_style.md "Choose the doc type": "If a page mixes them, split it"). L47-55 explanation sits inside a How-to, and L69-75 is a second task.
- R28: pass. Missing shared pages are a content gap, handled in Check 3 and by the shared-page tickets. They are not a format finding (FORMAT.MD, Stability).
- R29: pass. Steps are imperative and address the reader as "you".
- R30: pass. None of "simply", "just", or "easy" appear.
- R31: pass. UI labels are bold (**Deploy**, **Pull & Deploy**, **Capsule Source**).
- R32: pass. No value the reader types or selects needs code format.
- R33: pass. Controls are named by their text.
- R34: pass. No UI framework named.
- R35: pass. Links are in cards.
- R36: pass. No images or screenshots.
- R37: pass. Internal links point to docs paths. The form (no /docs/ prefix) is doubtful against the example in writing_style.md, so it is not a finding.
- R38: pass. Link text names the target (for example "[Deployments]", "[Logs]"). No "here".
- R39: pass. Link text is not a bare "here" and the link targets exist (see Check 3).
- R40: fail. FORMAT.MD decision test, "Description matches the goal": fails if it does not state what the reader sees or has at the end. Frontmatter description (L4-5) lists actions ("pull and deploy a newer tag, pin versions, change the image, and fix failed image deploys") and no end state. Pin versions is not covered by the page.
- R41: pass. DocCardList is imported and used.
- R42: pass. No custom styling.

## Tickets

### updates-1: Add doc type
- Type: Add doc type
- Title: Add doc_type: how-to to the frontmatter
- Problem: The frontmatter (L1-8) has no `doc_type`.
- Rule: FORMAT.MD, "Doc type frontmatter". Every doc must declare its type.
- Change: Add `doc_type: how-to` to the frontmatter. If updates-2 splits the page, add the matching value to each new doc.
- Done when: the frontmatter contains `doc_type: how-to`.

### updates-2: Split the page into one doc per type
- Type: Wrong doc type
- Title: Split the mixed page into separate docs
- Problem: The page mixes types. `## How image deploys work` (L47-51) and `## Image source` (L53-55) are explanation and reference. `## Change the image` (L69-75) is a second how-to task. The title is "How to Update a Deployed Docker Image".
- Rule: FORMAT.MD Step 1 (a mixed page fails). writing_style.md, "Choose the doc type": one page is one type.
- Change: Keep the update task as the How-to: Prerequisites, `## Update your Docker image`, and Troubleshooting. Move `## How image deploys work`, `## Image source`, and the background in `## Deploy a newer version` (L59) to an Explanation page, proposed at docs/products/docker-capsule/image/how-image-deploys-work.md. Move `## Change the image` to its own How-to, proposed at docs/products/docker-capsule/image/change-the-image.md.
- Done when: each resulting doc has one `doc_type` and passes its template, and the update How-to has only the four sections in how_to_format.md.

### updates-3: Put the goal steps inside Steps and end on the goal
- Type: Missing goal step
- Title: Move the goal steps into the numbered list and end on the new version running
- Problem: The goal steps sit outside `## Steps`: L61-64 (list under `## Deploy a newer version`) and L66. The step list under `## Update your Docker image` ends with "Roll back if needed" (L43-45), which does not show the new version running.
- Rule: how_to_format.md, Steps: "Steps contain only the actions needed to reach the goal" and "The last step must end with the reader seeing the goal." FORMAT.MD Check 1 (How-to).
- Change: Make one numbered list under `## Update your Docker image` that goes: 1. **Pull a new version** (On **Deploy**, click **Pull & Deploy** and confirm). 2. **Check the deployed digest** (L39-41). 3. **Check the new version is running**: the last step, which says the reader sees the new image version pulled and running on **Deploy**. Delete the duplicate list under `## Deploy a newer version`.
- Done when: every goal instruction is inside `## Steps`, and the last step says what the reader sees when the goal is reached.

### updates-4: Remove non-goal content
- Type: Remove content
- Title: Remove background and non-goal steps
- Problem: L14 and L16 are background and an "other guides" link between the title and Prerequisites. L35-37 ("Change the image reference") and L43-45 ("Roll back if needed") are inside the steps but are not needed for the goal.
- Rule: how_to_format.md, Title and description and Steps; the conversion table says "Explanations of product concepts" and "Other guides links" are removed.
- Change: Delete L14 and L16 and replace them with one or two sentences that repeat the new description and say what the reader sees at the end (see updates-8). Delete the two non-goal steps (L35-37 and L43-45). Their content goes to updates-2 (Change the image) or stays out of the page.
- Done when: the intro is one or two sentences and the steps contain only goal actions.

### updates-5: Create the Code Capsules account shared page
- Type: Shared page
- Title: Create shared page shared-create-an-account
- Problem: L22 links to /docs/shared/create-an-account. docs/shared/ does not exist.
- Rule: how_to_format.md, Prerequisites: "A How-to guide links to a shared page in docs/shared/." FORMAT.MD Check 3.
- Change: Create docs/shared/create-an-account.md (slug /shared/create-an-account). Outline: sign up for a Code Capsules account; open your Personal Team. Taken from the card description on L22.
- Done when: docs/shared/create-an-account.md exists and L22 resolves.

### shared-create-a-space
- Type: Shared page
- Title: Create shared page shared-create-a-space
- Problem: L23 links to /docs/shared/create-a-space. docs/shared/ does not exist.
- Rule: how_to_format.md, Prerequisites; FORMAT.MD Check 3.
- Change: Create docs/shared/create-a-space.md (slug /shared/create-a-space). Outline: create a Space to deploy into. Taken from the card description on L23.
- Done when: docs/shared/create-a-space.md exists and L23 resolves.

### shared-create-a-docker-capsule
- Type: Shared page
- Title: Create shared page shared-create-a-docker-capsule and link to it
- Problem: L24 links to /products/docker-capsule/git/deploy, which is not in docs/shared/ and is the Git build guide, not the image deploy.
- Rule: how_to_format.md, Prerequisites: link a shared page in docs/shared/. FORMAT.MD Check 2.
- Change: Create docs/shared/create-a-docker-capsule.md (slug /shared/create-a-docker-capsule) with the outline: create a Docker Capsule from an existing image. The content should be taken from docs/products/docker-capsule/image/deploy.md, which was not read for this check. Change L24 to href '/docs/shared/create-a-docker-capsule'.
- Done when: the shared page exists and L24 links to it.

### updates-8: Fix the template rules in the page
- Type: Format fix
- Title: Bring the page to the How-to template
- Problem: This ticket covers the Check 4 failures not covered above. It is the only Format fix for this doc.
- Rule: how_to_format.md, Title and description and Steps (R5, R9, R24, R40 in the checklist above). R2, R19, R21 and R27 are covered by updates-2, updates-3 and updates-4.
- Change:
  - Frontmatter `description` (L4-5): state what the reader sees at the end, matching the goal. Remove "pin versions" if the page does not cover it.
  - Under the title (L14, L16): one or two sentences that repeat the description.
  - Troubleshooting body L82: cut to one or two sentences (cause, then fix).
  - Troubleshooting body L89: cut to one or two sentences.
  - Sections: only `## Prerequisites`, `## Update your Docker image`, and `## Troubleshooting` remain (see updates-2).
  - Prerequisite cards: all hrefs under /docs/shared/ (see shared tickets).
- Done when: each rule in the checklist that is marked fail passes on a re-run.

## Proposed outline
Frontmatter: slug, title, description (goal end state), sidebar_label, doc_version: drift, doc_type: how-to
import DocCardList from '@theme/DocCardList';
# Update Your Docker Image (title may stay as is)
One or two sentences: pull the tag again and see the new image version running after the deploy.
## Prerequisites
  - 👤 Code Capsules account, /docs/shared/create-an-account
  - 📦 A Space, /docs/shared/create-a-space
  - 🛠️ Docker Capsule, /docs/shared/create-a-docker-capsule
## Update your Docker image
  1. **Pull a new version**: click Pull & Deploy on Deploy, confirm.
  2. **Check the deployed digest**: compare with the registry.
  3. **Check the new version is running**: the new image version is pulled and running on Deploy.
## Troubleshooting
  - Image deploy fails
  - Newer image not deployed
  - The image deploys but the app does not respond
