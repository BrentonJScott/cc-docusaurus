# Format report: deployments

**Run timestamp:** 2026-11-30-1133
**Doc file:** `docs/products/docker-capsule/deployments.md`
**Doc type:** how-to (not declared in frontmatter; decided from the page's steps and Prerequisites. Wrong doc type also raised, see deployments-2)
**Template used:** `formats/how_to_format.md` (with `formats/writing_style.md`)
**Feature and goal:** Manage Docker Container Deployments. GOAL: Expect to see build history and deployment settings on the Deploy tab.
**Format check:** fail

Note: `reports/` was not read, as instructed for this run, so the shared page tickets below were not checked against earlier run folders or open pull requests. Check those before filing.

## Content list (Check 1)

Labels: goal, prerequisite, remove. Under heading as it sits now.

1. Intro paragraph ("Every Docker Capsule deploy creates a build...") under `# Manage, Roll Back, and Track Your Deployments`: remove
2. Card "👤 Code Capsules account": prerequisite, under `## Prerequisites`
3. Card "📦 A Space": prerequisite, under `## Prerequisites`
4. Card "🛠️ Docker Capsule": prerequisite, under `## Prerequisites`
5. "**Open Deploy**" (select the Deploy tab): goal, under `## Manage your Docker deployments`
6. "**Change source**" (Edit in Capsule Source, saving starts a build): goal, under `## Manage your Docker deployments`
7. "**Pick a strategy**" (set the deployment strategy): goal, under `## Manage your Docker deployments`
8. "**Roll back**" (redeploy a previous successful build): remove, under `## Manage your Docker deployments`
9. "Open the Deploy tab to manage your capsule's source and deployment settings.": goal, under `## Deploy tab`
10. Click Edit in Capsule Source to change repo, branch, or image; saving starts a new build: goal, under `## Deploy tab` / `### Change the source`
11. Deployment strategy table (Rolling update, Recreate): remove, under `## Deploy tab` / `### Deployment strategy`
12. Click Edit next to Deployment Strategy; saving does not restart the capsule: goal, under `### Deployment strategy`
13. Builds panel lists recent builds; click View Logs or Deploy to roll back: goal, under `## Deploy tab` / `### Recent builds`
14. Code Capsules retains a limited number of successful builds: remove, under `### Recent builds`
15. The Deploy tab shows how many successful builds are stored: goal, under `### Recent builds`
16. Build lifecycle status table: remove, under `## Build lifecycle`
17. Open the Builds tab to view build history and logs; select a build; read the full log: remove, under `## View build logs`
18. From the Deploy tab, click View Logs to jump to the same view: remove, under `## View build logs`
19. Roll-back steps 1 to 3 (open Deploy, find a successful build, click Deploy): remove, under `## Roll back to a previous build`
20. Rolling back uses an existing build, with no new build or pull: remove, under `## Roll back to a previous build`
21. Successful deployments use the configured deployment strategy: remove, under `## Roll back to a previous build`
22. Troubleshooting entry "Cannot start a new build": troubleshooting, under `## Troubleshooting`
23. Troubleshooting entry "Build or deploy fails": troubleshooting, under `## Troubleshooting`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (how-to goal steps) | fail | Goal instructions outside `## Steps` (items 9, 10, 12, 13, 15). Step 4 is a remove item inside Steps (item 8). The last step does not show build history or deployment settings (R21). Feature goal does not appear as a step end. |
| Check 2: Prerequisites | fail | Prerequisites are listed as one DocCardList. Two linked shared pages do not exist: `docs/shared/` is missing (see shared-create-an-account, shared-create-a-space). |
| Check 3: Links | fail | `/docs/shared/create-an-account` and `/docs/shared/create-a-space` point to pages that do not exist. Other internal links resolve: `/products/docker-capsule/git/builds/`, `image/updates/`, `git/deploy`, `logs/`, `container-requirements/`, and anchor `#deployment-strategy`. No images in the doc. The fix for the two broken links is the two shared page tickets. |
| Check 4: Format and style | fail | Rules R1, R2, R4, R18, R21, R25, R29, R47 fail. See checklist below. |

### Check 4 checklist

Rules from `how_to_format.md` (R1 to R27) and `writing_style.md` (R28 to R46), in order.

- R1 (how_to, Sections: four sections in order, no others): fail. Extra headings `## Deploy tab`, `## Build lifecycle`, `## View build logs`, `## Roll back to a previous build`.
- R2 (how_to, Title and description: 1 to 2 sentences under title repeating description): fail. Under the title is "Every Docker Capsule deploy creates a build, whether ...", which is not the description text.
- R3 (how_to, Title and description: must state what reader sees at end, match goal): fail. Description is "Manage Docker Capsule deployments on Code Capsules: change the source, choose a deployment strategy, read build logs, and roll back to a previous build." It names tasks, not what the reader sees.
- R4 (how_to, Title and description: nothing else between title and Prerequisites): fail. The intro paragraph sits there.
- R5 (how_to, DocCardList import directly after frontmatter): pass. `import DocCardList from '@theme/DocCardList';`
- R6 (how_to, one `#` title): pass. One H1.
- R7 (how_to, Prerequisites: one DocCardList, one item per prerequisite): pass.
- R8 (how_to, type always `'link'`): pass.
- R9 (how_to, href shared pages as `/docs/shared/<page>`): pass. Existence is checked in Check 3.
- R10 (how_to, label: one emoji then 2 to 4 words): pass.
- R11 (how_to, description: one line): pass.
- R12 (how_to, same emoji for same prerequisite, from emoji table): pass.
- R13 (how_to, do not explain prerequisites on the page): pass.
- R14 (how_to, Steps heading `## <Verb> your <Thing>`): pass. `## Manage your Docker deployments`.
- R15 (how_to, steps are one numbered list directly under heading): pass.
- R16 (how_to, bold title on first line, no "Step N:"): pass.
- R17 (how_to, step description one to three sentences): pass.
- R18 (how_to, steps contain only actions needed for the goal): fail. Step 4 "**Roll back**" is not needed for the goal.
- R19 (how_to, each step is one action or one screen): pass.
- R20 (how_to, steps have no images, tips, or admonitions): pass.
- R21 (how_to, last step ends with reader seeing the goal): fail. Last step "**Roll back**" ends with "redeploy a previous successful build."
- R22 (how_to, Troubleshooting has at least one entry): pass.
- R23 (how_to, each entry is one `<details>` block): pass.
- R24 (how_to, summary is one line): pass.
- R25 (how_to, body is one or two sentences): fail. "Build or deploy fails" body has three sentences: "For a capsule deployed from Git, see [Troubleshooting builds](...).", "For a capsule deployed from an existing image, see [Image deploy fails](...).", and "If the deploy succeeds but your application does not work at runtime, see [Logs](...) and [Container requirements](...)."
- R26 (how_to, blank line after summary and before `</details>`): pass.
- R27 (how_to, built-in pieces only, no custom components, CSS, or inline style): pass.
- R28 (writing_style, frontmatter has slug, title, description, sidebar_label, doc_version: drift): pass. `doc_type` is missing and is raised as Add doc type.
- R29 (writing_style, one `#` title with 1 to 2 sentences under it repeating description): fail. Same text as R2.
- R30 (writing_style, pages with cards import DocCardList after frontmatter): pass.
- R31 (writing_style, shared prerequisite pages live in `docs/shared/` and are linked, not repeated): pass. Links are present; existence is Check 3.
- R32 (writing_style, address reader as "you", imperative steps): pass.
- R33 (writing_style, no "simply," "just," "easy"): pass. None found.
- R34 (writing_style, UI labels in bold): pass. For example **Deploy**, **Edit**, **Capsule Source**, **Deployment Strategy**, **View Logs**.
- R35 (writing_style, values typed or selected in code format): pass. For example `3 / 5 successful builds`.
- R36 (writing_style, name controls by what they say, not colour or position alone): pass. "the list on the left" also names the list.
- R37 (writing_style, do not name UI frameworks): pass.
- R38 (writing_style, prerequisites and next steps as DocCardList, not bullets): pass.
- R39 (writing_style, card title 2 to 5 words, description one line): pass.
- R40 (writing_style, card emoji from table): pass. 👤, 📦, 🛠️ are in the table.
- R41 (writing_style, a card needs a link): pass.
- R42 (writing_style, numbered step format with bold title alone on first line): pass.
- R43 (writing_style, troubleshooting as plain `<details>`, no style prop): pass.
- R44 (writing_style, internal links use docs path, never live product site URL): pass. No live-site URLs found. Links use docs paths without the `/docs` prefix; the rule is read as concerning live-site URLs.
- R45 (writing_style, link text says where the link goes, never "here"): pass.
- R46 (writing_style, no screenshots or images): pass.
- R47 (writing_style, one page is one type): fail. The page mixes How-to steps with Reference tables (Deployment strategy, Build lifecycle) and explanation text (builds retained, roll back concept).

## Tickets

### deployments-1: Add doc type
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to the frontmatter.
- **Problem:** The frontmatter (lines 1 to 8) has no `doc_type` key.
- **Rule:** `FORMAT.MD`, Doc type frontmatter: every doc must declare its type.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### deployments-2: Split the mixed content by doc type
- **Type:** Wrong doc type
- **Title:** Split the page so it covers one task.
- **Problem:** The page mixes a How-to (`## Manage your Docker deployments`, `## Roll back to a previous build`), a Reference table (`### Deployment strategy`, `## Build lifecycle`), and explanation text (`### Recent builds`, "Code Capsules retains a limited number of successful builds").
- **Rule:** `FORMAT.MD`, Step 1: a page that mixes types fails. `writing_style.md`: one page is one type.
- **Change:** Keep the Deploy tab steps in this How-to (see deployments-3). Move `## Build lifecycle` and the strategy table to a new Reference page under `docs/products/docker-capsule/`. Move the retained-builds rule to an Explanation page. Remove the roll-back section per deployments-4. The How-to template has no Related section, so the owner decides where the new pages are linked.
- **Done when:** This page has only How-to sections, and the Reference and Explanation parts exist as their own docs.

### deployments-3: Make the steps reach the goal
- **Type:** Missing goal step
- **Title:** Make the steps end with build history and deployment settings on the Deploy tab.
- **Problem:** Goal instructions sit under `## Deploy tab` and `### Recent builds`, outside `## Manage your Docker deployments`. The last step, "**Roll back**", does not show build history or settings.
- **Rule:** `how_to_format.md`, Steps: the last step must end with the reader seeing the goal. Check 1: goal instructions must be inside `## Steps`.
- **Change:** Move the goal instructions (items 9, 10, 12, 13, 15) into the steps. Replace step 4 with a step that ends with the reader seeing build history and deployment settings on the **Deploy** tab.
- **Done when:** Every goal instruction is in the steps, and the last step names what the reader sees on the **Deploy** tab.

### deployments-4: Remove content that is not needed for the goal
- **Type:** Remove content
- **Title:** Remove the content labelled remove.
- **Problem:** The intro paragraph (under the title), step "**Roll back**", `## View build logs`, `## Roll back to a previous build`, and the retained-builds sentence all sit in the doc but are not needed for the goal.
- **Rule:** `how_to_format.md`, Steps and Sections: no other sections, no steps beyond the goal, nothing between the title and Prerequisites. Check 1 `remove` label.
- **Change:** Delete the intro paragraph, the "**Roll back**" step, the `## View build logs` section, the `## Roll back to a previous build` section, and the sentence "Code Capsules retains a limited number of successful builds per capsule." Items 11 and 16 move under deployments-2.
- **Done when:** None of these texts remain in the doc.

### deployments-5: Fix the title, description, sections, and troubleshooting
- **Type:** Format fix
- **Title:** Bring the page in line with the How-to template.
- **Problem:** See the checklist rules R1, R2, R3, R4, R25, R29.
- **Rule:** `how_to_format.md`, Sections, Title and description, Troubleshooting. `writing_style.md`, Every doc.
- **Change (checklist):**
  - [ ] Rewrite the description to say what the reader sees at the end: build history and deployment settings on the **Deploy** tab.
  - [ ] Put one or two sentences directly under the `#` title that repeat the description.
  - [ ] Delete the extra sections `## Deploy tab`, `## Build lifecycle`, `## View build logs`, `## Roll back to a previous build`. Their content goes per deployments-2 to deployments-4.
  - [ ] In "Build or deploy fails", cut the body to one or two sentences.
- **Done when:** The doc has the four How-to sections in order, the title lines match the description, and every troubleshooting body is one or two sentences.

### shared-create-an-account
- **Type:** Shared page
- **Title:** Create the shared account page.
- **Problem:** `/docs/shared/create-an-account` is linked from Prerequisites in `docs/products/docker-capsule/deployments.md`. `docs/shared/` does not exist.
- **Rule:** `FORMAT.MD`, Check 2 and Shared page ticket. `writing_style.md`, Every doc: shared prerequisite pages live in `docs/shared/`.
- **Change:** Create `docs/shared/create-an-account.md`. Outline, from the prerequisite card "Sign up and open your Personal Team.": sign up for a Code Capsules account, and open your Personal Team.
- **Done when:** The file exists at that path and its slug resolves to `/docs/shared/create-an-account`.

### shared-create-a-space
- **Type:** Shared page
- **Title:** Create the shared Space page.
- **Problem:** `/docs/shared/create-a-space` is linked from Prerequisites in `docs/products/docker-capsule/deployments.md`. `docs/shared/` does not exist.
- **Rule:** `FORMAT.MD`, Check 2 and Shared page ticket. `writing_style.md`, Every doc: shared prerequisite pages live in `docs/shared/`.
- **Change:** Create `docs/shared/create-a-space.md`. Outline, from the prerequisite card "Create a Space to deploy into.": create a Space, and name it.
- **Done when:** The file exists at that path and its slug resolves to `/docs/shared/create-a-space`.

## Proposed outline (How-to template)

- Frontmatter: `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, and `doc_type: how-to`
- `import DocCardList from '@theme/DocCardList';`
- `# Manage Your Docker Deployments` (or the existing title, if kept)
- One or two sentences that repeat the description and say the reader sees build history and deployment settings on the **Deploy** tab
- `## Prerequisites`: one DocCardList with cards 👤 Code Capsules account (`/docs/shared/create-an-account`), 📦 A Space (`/docs/shared/create-a-space`), and 🛠️ Docker Capsule (`/products/docker-capsule/git/deploy`)
- `## Manage your Docker deployments`: numbered steps
  1. **Open Deploy**
  2. **Change source**
  3. **Pick a strategy**
  4. **See your build history and settings** (ends with the reader seeing build history and deployment settings on the **Deploy** tab)
- `## Troubleshooting`
  - `<details>` "Cannot start a new build": one-sentence fix
  - `<details>` "Build or deploy fails": one or two sentences, cause then fix

Reference content (build lifecycle, deployment strategy) and explanation content (retained builds) move to their own docs per deployments-2.
