# Format report: configure

## Header

- Run timestamp: 2026-11-30-1102
- Doc file: `docs/products/docker-capsule/configure.md`
- Doc type: how-to (frontmatter `doc_type: how-to`, matches the page)
- Template used: `formats/how_to_format.md` (with `formats/writing_style.md`)
- Feature and goal: Configure a Docker Container (GOAL: Expect to see updated capsule parameters and environment variables saved)
- Note: `DOCUMENTED_FEATURES.md` is not in the repo. The goal above is taken from the run brief.
- Format check: fail

## Content list (Check 1)

Heading in brackets is the section the item sits under.

1. "Update the capsule parameters and environment variables ... your saved values appear on the **Config** tab." (goal, description under title)
2. Card "👤 Code Capsules account" (prerequisite, [Prerequisites])
3. Card "📦 A Space" (prerequisite, [Prerequisites])
4. Card "🛠️ Docker Capsule" (prerequisite, [Prerequisites])
5. "In your Space, open the Docker Capsule and click the **Config** tab." (goal, [Configure your Docker container], step 1 Open Config)
6. "In **Capsule Parameters**, click **Edit** next to **Build**." (goal, step 2 Save the build parameters)
7. Set **Docker File** to the Dockerfile path (default `/Dockerfile`). (goal, step 2)
8. Set **Docker Build Context** (default `/`). (goal, step 2)
9. "Click **Save**, then confirm. Saving rebuilds and deploys the capsule." (goal, step 2)
10. "In **Capsule Parameters**, click **Edit** next to **Runtime**." (goal, step 3 Save the runtime parameters)
11. Set **Network port** (default `3000`). (goal, step 3)
12. Set **Health Check**. (goal, step 3)
13. Set **Endpoint**. (goal, step 3)
14. "Click **Save**, then confirm. Saving redeploys the capsule without a new build." (goal, step 3)
15. "In the environment variables section of **Config**, click **Key/Val Editor**." (goal, step 4 Save the environment variables)
16. Enter **Name**: the variable name. (goal, step 4)
17. Enter **Value**: the variable value. (goal, step 4)
18. "Click **Save**. The capsule restarts with the new values." (goal, step 4, last step)
19. "Refresh the Capsule page and confirm you clicked **Save** on the correct section." (goal, [Troubleshooting], not inside Steps)

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Decide the doc type | pass | Single task, one goal, `doc_type: how-to` matches the page. |
| Check 1: Content | fail | Last step does not say what the reader sees when the goal is reached (item 18). All other goal instructions are inside `## Configure your Docker container`. No prerequisite or remove instruction is inside Steps. |
| Check 2: Prerequisites | pass | All three prerequisites (items 2-4) are in `## Prerequisites` as linked cards. None is explained on the page. |
| Check 3: Links | pass | The three shared links resolve: `docs/shared/create-an-account.md`, `docs/shared/create-a-space.md`, `docs/shared/deploy-a-docker-capsule.md`. No images. |
| Check 4: Format and style | fail | Rule R23 fails. All other rules pass (checklist below). |

## Check 4 checklist

Rules R1-R22 and R24-R40 are from `how_to_format.md` and `writing_style.md`.

- R1 (no custom components, CSS, inline style props, or extra files): pass. Only `DocCardList` and plain `<details>` are used, with no `style` prop.
- R2 (sections in order, no others): pass. Title, `## Prerequisites`, `## Configure your Docker container`, `## Troubleshooting`.
- R3 (no Goal, Screenshots, Setup, Next steps, or Video sections): pass. Text absent.
- R4 (import `DocCardList` directly after frontmatter): pass. Line 11.
- R5 (one `#` title): pass. Line 13.
- R6 (one or two sentences under the title, repeating the description, matching the goal): pass. Line 15 repeats the description.
- R7 (nothing between title and `## Prerequisites`): pass.
- R8 (Prerequisites is one `DocCardList`, one item per prerequisite): pass. Lines 19-25.
- R9 (item `type` is `'link'`): pass.
- R10 (`href` is `/docs/shared/<page>`): pass.
- R11 (label is one emoji then two to four words): pass. "👤 Code Capsules account" (3 words), "📦 A Space" (2), "🛠️ Docker Capsule" (2).
- R12 (description is one line): pass.
- R13 (emoji from the writing_style table, same for the same prerequisite): pass. 👤, 📦, and 🛠️ are all in the table.
- R14 (prerequisites are not explained on the page): pass.
- R15 (heading `## <Verb> your <Thing>`): pass. "## Configure your Docker container".
- R16 (steps are one numbered list directly under the heading): pass.
- R17 (each step has a bold title alone on its first line, a blank line, then a description): pass.
- R18 (no "Step N:"): pass.
- R19 (description is one to three short sentences, or a bulleted list for several values): pass. Prose sentences per step are 3, 3, 3 and 3 (step 1 has 1). Values are in bullets.
- R20 (steps contain only actions needed for the goal): pass.
- R21 (one action or one screen per step; visible screen names in bold): pass. **Capsule Parameters**, **Config**, and **Key/Val Editor** are bold.
- R22 (steps contain no images, tips, or admonitions): pass.
- R23 (the last step must end with the reader seeing the goal): **fail**. Quoted text: "Click **Save**. The capsule restarts with the new values." The sentence does not say what the reader sees on **Config**.
- R24 (Troubleshooting has at least one entry): pass.
- R25 (each entry is one `<details>` block): pass.
- R26 (`<summary>` is one line): pass. "Changes did not save".
- R27 (body is one or two sentences, cause then fix): pass. Two sentences.
- R28 (blank line after `</summary>` and before `</details>`): pass. Lines 65 and 67.
- R29 (frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`): pass.
- R30 (frontmatter declares `doc_type` with an allowed value): pass. `how-to`.
- R31 (address the reader as "you"; steps in the imperative): pass.
- R32 (no "simply", "just", or "easy"): pass. Text absent.
- R33 (UI labels in bold, as on screen): pass.
- R34 (values the reader types or selects in code format): pass. `/Dockerfile`, `/`, `3000`.
- R35 (no UI framework names): pass.
- R36 (card title two to five words; description one line; card has a link): pass.
- R37 (shared pages are linked, never repeated): pass.
- R38 (no screenshots or images): pass.
- R39 (internal links use the `/docs/` path, link text says where it goes): pass. No body links.
- R40 (Docs and card emoji rules from writing_style): pass.

## Tickets

### configure-1: Missing goal step

- **ID**: configure-1
- **Type**: Missing goal step
- **Title**: End the last step with what the reader sees on Config
- **Problem**: Under `## Configure your Docker container`, step 4 **Save the environment variables** ends with "Click **Save**. The capsule restarts with the new values." It doesn't say the reader sees the saved values. The intro says "your saved values appear on the **Config** tab", but the last step does not.
- **Rule**: `FORMAT.MD` Check 1, How-to guide goal steps: the last step must say what the reader should see when the goal is reached. `how_to_format.md`, Steps: "The last step **must** end with the reader seeing the goal."
- **Change**: Rewrite the last sentence of step 4 so the reader ends by seeing the saved values on the **Config** tab, for example: "Click **Save**. On **Config**, the environment variables list shows your new names and values." Keep the restart note if it is needed.
- **Done when**: The last step of `## Configure your Docker container` ends with the reader seeing the saved parameters and environment variables on **Config**, and it matches the goal.

### configure-2: Format fix

- **ID**: configure-2
- **Type**: Format fix
- **Title**: Make the last step end with the goal
- **Problem**: Step 4 in `## Configure your Docker container` fails `how_to_format.md`, Steps.
- **Rule**: `how_to_format.md`, Steps: "The last step **must** end with the reader seeing the goal." (Check 4 rule R23)
- **Change**:
  - [ ] Apply the change from configure-1 to the last sentence of step 4 (the **Save the environment variables** step).
- **Done when**: Rule R23 passes on the next format check, and no other rule in this report fails.

## Proposed outline

- Title: Configure Your Docker Container (`#`)
- Description: "Update the capsule parameters and environment variables of a Docker Capsule on Code Capsules. When you finish, your saved values appear on the **Config** tab." (repeated under the title)
- `## Prerequisites`: one `DocCardList` with 👤 Code Capsules account, 📦 A Space, and 🛠️ Docker Capsule, linked to the shared pages (no change)
- `## Configure your Docker container`: numbered steps, no change except the last step
  1. **Open Config**
  2. **Save the build parameters**
  3. **Save the runtime parameters**
  4. **Save the environment variables** (last sentence changed per configure-1)
- `## Troubleshooting`: one `<details>` entry, "Changes did not save" (no change)
