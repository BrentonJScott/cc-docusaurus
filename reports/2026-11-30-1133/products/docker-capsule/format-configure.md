# Format check: docs/products/docker-capsule/configure.md

- Run timestamp: 2026-11-30-1133
- Doc file: docs/products/docker-capsule/configure.md
- Doc type: how-to (frontmatter has no `doc_type`; the page mixes how-to steps with reference tables and explanations, see Wrong doc type)
- Template used: formats/how_to_format.md
- Feature and goal: Configure a Docker Container (GOAL: Expect to see updated capsule parameters and environment variables saved)
- Format check: fail

## Content list (Check 1)

Numbered top to bottom. Labels: goal, prerequisite, remove.

1. Under the title: "Configure a Docker Capsule in the **Config** tab. Settings here control ... Space. Most settings apply ... Settings marked **Git deployments only** ..." (4 sentences). Heading: under `#` title. Label: remove.
2. "The capsule source and deployment strategy are managed in the **Deploy** tab ... see Deployments." Heading: under `#` title. Label: remove.
3. Card "👤 Code Capsules account" (`/docs/shared/create-an-account`). Heading: `## Prerequisites`. Label: prerequisite.
4. Card "📦 A Space" (`/docs/shared/create-a-space`). Heading: `## Prerequisites`. Label: prerequisite.
5. Card "🛠️ Docker Capsule" (`/products/docker-capsule/git/deploy`). Heading: `## Prerequisites`. Label: prerequisite.
6. "Edit build settings (Git only)": set Docker File and Docker Build Context, save. Heading: `## Configure your Docker capsule`, step 1. Label: goal.
7. "Edit runtime settings": set Network port and Health Check, save. Heading: step 2. Label: goal.
8. "Set environment variables": add or edit variables, click Save. Heading: step 3. Label: goal.
9. "Bind data capsules": bind Database or Storage capsules. Heading: step 4. Label: remove.
10. "The **Capsule Parameters** section is split into Build and Runtime ..." Heading: `## Capsule parameters`. Label: remove.
11. Table of Build and Runtime settings and save behaviour. Heading: `## Capsule parameters`. Label: remove.
12. "To change a setting" steps 1-3 (click Edit, update settings, click Save then confirm). Heading: `## Capsule parameters`. Label: goal. Outside `## Steps`.
13. "You can edit one section at a time." Heading: `## Capsule parameters`. Label: remove.
14. Note that build settings only show for Git deployments, and image deployments are not built. Heading: `### Build settings`. Label: remove.
15. Docker File explanation and examples table. Heading: `#### Docker File`. Label: remove.
16. Docker Build Context explanation, including public Git URL note. Heading: `#### Docker Build Context`. Label: remove.
17. Network port explanation, default 3000, PORT variable, links. Heading: `#### Network port`. Label: remove.
18. Health check explanation sentence. Heading: `#### Health check`. Label: remove.
19. Health check steps 1-4 (click Edit next to Runtime, set Health Check, enter Endpoint, click Save). Heading: `#### Health check`. Label: goal. Outside `## Steps`.
20. Platform-injected variables table (PORT, APP_URL). Heading: `## Environment variables`. Label: remove.
21. Custom environment variable steps 1-4 (open Config, click Key/Val Editor or Text Editor, enter Name and Value, click Save). Heading: `## Environment variables`. Label: goal. Outside `## Steps`. Last item does not say what the reader sees.
22. "Saving environment variables restarts the capsule with the new values. A new build is not required." Heading: `## Environment variables`. Label: remove.
23. "To view sensitive values, click **show** ..." Heading: `## Environment variables`. Label: remove.
24. Database Capsule: link to docs, click View, click + to create `DATABASE_URL`. Heading: `## Connect data capsules`. Label: remove.
25. Storage Capsule: explanation and bind instruction, `PERSISTENT_STORAGE_DIR`. Heading: `## Connect data capsules`. Label: remove.
26. Troubleshooting entry "Changes did not save". Heading: `## Troubleshooting`. Not labelled (template section).

Check 1 failures: goal instructions 12, 19 and 21 sit outside `## Steps`. Step 4 (item 9) is a `remove` inside `## Steps`. The steps stop before the goal: the last step does not say the reader sees the saved parameters and environment variables.

## Check results

| Check | Applies to how-to | Status | Reason |
|---|---|---|---|
| Check 1: Content (goal steps) | yes | fail | Goal instructions 12, 19, 21 are outside `## Steps`. Step 4 is `remove` inside `## Steps`. Steps do not reach the goal. `## Goal`-style description does not state the saved outcome. |
| Check 2: Prerequisites | yes | fail | Prerequisite 5 links to a How-to guide, not a `docs/shared/` page. Shared pages `docs/shared/create-an-account`, `docs/shared/create-a-space` do not exist (no file at those paths). |
| Check 3: Links | yes | fail | `/platform/capsules/health-checks/`, `/products/database-capsule/`, `/products/storage-capsule/deploy/` have no file at the matching path. No images. No live-site links. See caveats. |
| Check 4: Format and style | yes | fail | See rule checklist below. |
| Step 1: doc type | yes | fail | No `doc_type`. Page mixes how-to steps with reference tables and explanations. |

Caveats: the check did not read other guides, reports/ folders or open pull requests, as instructed. So (a) Check 2 did not confirm whether a Shared page ticket already exists in earlier runs or open PRs, and (b) Check 3 matched links by file path only, not by frontmatter slug, and did not verify the `#images-that-use-a-fixed-port` anchor.

## Check 4 rule checklist (how_to_format.md and writing_style.md)

- R1 (how_to Sections: these sections, in this order, and no others): fail. Text: `## Capsule parameters`, `## Environment variables`, `## Connect data capsules` are extra `##` sections between the steps and Troubleshooting.
- R2 (how_to Sections: "No other sections: no Goal, Screenshots, Setup, Next steps, or Video guides"): fail. Same three headings.
- R3 (how_to Title: import DocCardList directly after frontmatter): pass. Line 10.
- R4 (how_to Title: one `#` title): pass. Line 12.
- R5 (how_to Title: one or two sentences directly under title that repeat the description and match the goal): fail. Line 14 has four sentences and does not repeat the frontmatter description.
- R6 (how_to Title: nothing else between title and `## Prerequisites`): fail. Line 16 ("The capsule source and deployment strategy ...") sits there.
- R7 (how_to Prerequisites: one `<DocCardList>`): pass. Lines 20-26.
- R8 (how_to Prerequisites: type always `'link'`): pass.
- R9 (how_to Prerequisites: href is a shared page `/docs/shared/<page>`): fail. Line 24: `href: '/products/docker-capsule/git/deploy'`.
- R10 (how_to Prerequisites: label is one emoji then two to four words): pass.
- R11 (how_to Prerequisites: description is one line): pass.
- R12 (writing_style emoji table): pass. 👤, 📦 and 🛠️ are in the table.
- R13 (how_to Prerequisites: don't explain a prerequisite on the page): pass.
- R14 (how_to Steps: heading `## <Verb> your <Thing>`): pass. Line 29: `## Configure your Docker capsule`.
- R15 (how_to Steps: one numbered list directly under the heading): pass. Lines 31-45 for steps 1-4.
- R16 (how_to Steps: bold title alone on first line, no "Step N:"): pass.
- R17 (how_to Steps: description one to three sentences or a short bulleted list): pass.
- R18 (how_to Steps: only actions needed to reach the goal): fail. Step 4 "**Bind data capsules**" (line 43-45).
- R19 (how_to Steps: each step one action or screen, visible screen names bold): pass.
- R20 (how_to Steps: no images, tips, or admonitions): pass.
- R21 (how_to Steps: last step ends with the reader seeing the goal): fail. Step 4 ends "Bind Database or Storage capsules from **Data capsules** on **Config**."
- R22 (how_to Troubleshooting: at least one entry): pass. Line 147.
- R23 (how_to Troubleshooting: each entry is one `<details>` block with one-line `<summary>`): pass.
- R24 (how_to Troubleshooting: body one or two sentences, cause then fix): pass. Two sentences.
- R25 (how_to Troubleshooting: blank line after `<summary>` and before `</details>`): pass.
- R26 (how_to Title and description: description says what the reader will see at the end): fail. Frontmatter line 5 lists actions only and does not say the saved parameters and environment variables are visible.
- R27 (writing_style Every doc: frontmatter keys slug, title, description, sidebar_label, doc_version: drift): pass. Lines 2-7. The missing `doc_type` is the Add doc type ticket, not a checklist rule.
- R28 (how_to Page pieces: no custom components, CSS, inline `style`, or other files): pass.
- R29 (how_to Layout and writing_style Choose the doc type: one page is one type): fail. Text: Step 1 mixed-type finding.
- R30 (writing_style Words: no "simply", "just", "easy"): pass. None found.
- R31 (writing_style Words: UI labels in bold): pass.
- R32 (writing_style Words: values the reader types in code format): pass.
- R33 (writing_style Page pieces: lists of links are `DocCardList` cards, not bullets): pass.
- R34 (writing_style Links: link text says where it goes, never "here"): pass.
- R35 (writing_style Links: no screenshots or images): pass.
- R36 (writing_style Every doc: shared prerequisite pages live in `docs/shared/`, linked, not repeated): pass. Steps are not repeated from shared pages.
- R37 (writing_style Links: internal links use the docs path, such as `/docs/shared/...`): pass, doubtful. Links to `/products/...` and `/platform/...` use slug paths. Not treated as a finding under the subjective rule.

## Tickets

### configure-1: Add doc type
- Type: Add doc type
- Problem: `docs/products/docker-capsule/configure.md` frontmatter (lines 1-8) has no `doc_type`.
- Rule: FORMAT.MD, Doc type frontmatter.
- Change: add `doc_type: how-to` to the frontmatter. Do this after the split in configure-2 if the page keeps the how-to type.
- Done when: the frontmatter contains `doc_type: how-to`.

### configure-2: Split the page by doc type
- Type: Wrong doc type
- Title: Split configure.md into a how-to guide, a Reference page, and an Explanation.
- Problem: The page is a how-to (`## Configure your Docker capsule`) but also contains reference tables (`## Capsule parameters` table, Docker File examples table, platform variables table) and explanations (Build settings, Docker Build Context, Network port, Health check intro, Save behaviour).
- Rule: FORMAT.MD Step 1 (mixed types fail); writing_style.md, Choose the doc type ("One page is one type").
- Change:
  - Keep in configure.md (how-to): intro sentence rewritten per configure-3, Prerequisites, `## Configure your Docker capsule` steps (goal steps only, see configure-4), Troubleshooting.
  - Move the settings tables, Docker File examples, and platform variables table to a new Reference page, proposed `docs/products/docker-capsule/configure-reference.md`, with `doc_type: reference` and the template in reference_format.md (Overview, one `##` per subject, Related with two to five cards).
  - Move the explanations of Build settings, Docker Build Context, Network port, and Health check to a new Explanation page, proposed `docs/products/docker-capsule/configure-concepts.md`, with `doc_type: explanation`. Use the template in explanation_format.md. Its Related card list links back to configure.md.
  - Delete the Data capsules sections as described in configure-5 (they already belong to the Database and Storage capsule docs).
- Done when: each of the three pages passes its own template check, and each links to the others from its Related or Prerequisites section.

### configure-3: Fix the how-to template layout
- Type: Format fix
- Title: Bring configure.md to the how-to template.
- Problem and rule, by item:
  - [ ] Line 14, four sentences under the title. Rule: how_to_format.md, Title and description (one or two sentences, repeat the description). Change: replace with one sentence that repeats the new description.
  - [ ] Line 5, frontmatter description lists actions only. Rule: how_to_format.md, Title and description (say what the reader sees at the end). Change: set description to "Save updated Docker Capsule parameters and environment variables in the Config tab, and see them applied to your capsule." (Use the same sentence under the title.)
  - [ ] Line 16, sentence between title and `## Prerequisites`. Rule: how_to_format.md, Title and description (nothing else in between). Change: delete the line. Its link to Deployments moves to configure-2 Related.
  - [ ] Line 24, card href `/products/docker-capsule/git/deploy`. Rule: how_to_format.md, Prerequisites (href must be `/docs/shared/<page>`). Change: link to the shared page from shared-create-a-docker-capsule.
  - [ ] Lines 47-146, extra `##` sections `## Capsule parameters`, `## Environment variables`, `## Connect data capsules`. Rule: how_to_format.md, Sections (no other sections). Change: delete the headings; their goal content goes into `## Configure your Docker capsule` (configure-4), their reference and explanation content goes to configure-2.
- Done when: the `##` headings in configure.md are exactly `## Prerequisites`, `## Configure your Docker capsule`, `## Troubleshooting`, and the lines in this ticket are gone.

### configure-4: Missing goal steps
- Type: Missing goal step
- Title: Bring the steps to the goal and move goal instructions into `## Steps`.
- Problem: Goal instructions sit outside `## Configure your Docker capsule`: "To change a setting" steps 1-3 (line 56-60), Health check steps 1-4 (lines 101-104), and custom environment variable steps 1-4 (lines 119-122). Step 4 "**Bind data capsules**" (line 43-45) is not needed for the goal. The last step does not say what the reader sees.
- Rule: how_to_format.md, Steps (only goal actions; last step ends with the goal). FORMAT.MD Check 1 (goal instructions must be inside Steps).
- Change: rewrite `## Configure your Docker capsule` as one numbered list with: 1. Edit build settings (Git only); 2. Edit runtime settings, including Health Check; 3. Set environment variables; 4. Save and check the changes, ending with "Capsule Parameters shows your new values, and **Environment Variables** lists your saved variables." Delete step 4 "Bind data capsules".
- Done when: every goal instruction is in the one numbered list and the last step names the saved parameters and environment variables the reader sees.

### configure-5: Remove content not needed for the goal
- Type: Remove content
- Title: Delete content labelled remove that does not move to a new page.
- Problem: Lines 14 (intro sentence), 62 ("You can edit one section at a time."), 67 (Git-only note), 126 ("To view sensitive values, click **show** ..."), and the Data capsules sections (lines 128-144) are not needed for the goal.
- Rule: FORMAT.MD Check 1 (`remove` labels); how_to_format.md, Converting an existing guide ("Explanations of product concepts" and "Other guides" links removed).
- Change: delete these items after configure-2 has moved any content that belongs on the new pages. The Data capsules content belongs with the Database and Storage capsule docs, so delete it here.
- Done when: none of these passages remain in configure.md.

### configure-6: Fix links with no matching page
- Type: Broken link
- Title: Fix or remove three internal links with no matching file.
- Problem: `/platform/capsules/health-checks/` (line 106), `/products/database-capsule/` (line 132), and `/products/storage-capsule/deploy/` (line 140) have no file at the matching path (`docs/platform/capsules/health-checks.md` or `/index.md`, `docs/products/database-capsule.md` or `/index.md`, `docs/products/storage-capsule/deploy.md` or `/index.md`).
- Rule: FORMAT.MD Check 3 (internal links must point to a page in docs/).
- Change: confirm each target page's `slug` in its frontmatter. If it exists under a different path, update the link. If it does not, remove the link. Links that move to the Explanation page in configure-2 should be fixed there.
- Done when: each link resolves to a page in docs/ by slug.

### shared-create-an-account
- Type: Shared page
- Title: Create the shared page "Create an account" for Code Capsules.
- Problem: Prerequisite card 3 links to `/docs/shared/create-an-account` (line 22), and `docs/shared/` does not exist.
- Rule: FORMAT.MD Check 2; how_to_format.md, Prerequisites.
- Change: create `docs/shared/create-an-account.md`. Outline: sign up for Code Capsules, open the Personal Team dashboard. Keep the card link as is.
- Done when: the file exists and the card in configure.md links to it.

### shared-create-a-space
- Type: Shared page
- Title: Create the shared page "Create a Space".
- Problem: Prerequisite card 4 links to `/docs/shared/create-a-space` (line 23), and `docs/shared/` does not exist.
- Rule: FORMAT.MD Check 2; how_to_format.md, Prerequisites.
- Change: create `docs/shared/create-a-space.md`. Outline: create a Space in the dashboard to deploy into.
- Done when: the file exists and the card in configure.md links to it.

### shared-create-a-docker-capsule
- Type: Shared page
- Title: Create the shared page "Create a Docker Capsule".
- Problem: Prerequisite card 5 links to `/products/docker-capsule/git/deploy` (line 24), a How-to guide, not a shared page.
- Rule: FORMAT.MD Check 2; how_to_format.md, Prerequisites (href is a shared page).
- Change: create `docs/shared/create-a-docker-capsule.md` with a short outline: create a Docker Capsule in a Space, from Git or from an image, and link to the deploy guides. Point the card at it.
- Done when: the file exists and the card in configure.md links to it.

Note for the pull request: the shared page tickets (shared-create-an-account, shared-create-a-space, shared-create-a-docker-capsule) should be picked up first. Check 2 cannot pass until they exist.

## Proposed outline (how-to template)

- Frontmatter: slug, title, description (outcome sentence), sidebar_label, doc_version: drift, and doc_type: how-to.
- `import DocCardList from '@theme/DocCardList';`
- `# Configure Your Docker Container`
- One sentence matching the description.
- `## Prerequisites`: DocCardList with the three cards (shared pages only).
- `## Configure your Docker capsule`: numbered steps 1-4 as in configure-4.
- `## Troubleshooting`: the "Changes did not save" details block.
