# Format check: Build and Auto-Deploy Your Dockerfile From Git

- Run timestamp: 2026-11-30-1133
- Doc file: docs/products/docker-capsule/git/builds.md
- Doc type: how-to (frontmatter has no `doc_type`; page also mixes explanation and reference content, see builds-2)
- Template used: formats/how_to_format.md, with formats/writing_style.md
- Feature and goal: Build and Auto-Deploy a Dockerfile From Git (GOAL: Expect a new build to start from the repository when a build is triggered)
- Format check: fail

Run limits: the feature and goal came from the run request, so DOCUMENTED_FEATURES.md and git sync were not read. No other guides and no reports/ folder were read, so existing shared-page tickets could not be checked (FORMAT.MD Check 2). Anchors on linked pages (`#docker-file`, `#docker-build-context`) were not verified because configure.md was not read; only page paths were checked.

## Content list (Check 1)

| # | Instruction or statement | Label | Heading it sits under |
|---|---|---|---|
| 1 | "When your Docker Capsule is deployed from Git, Code Capsules builds a new image from your repository each time a build starts, then deploys it." | remove | Under title, before Prerequisites |
| 2 | "This page covers how builds are triggered and configured." | remove | Under title, before Prerequisites |
| 3 | "For build history, logs, and rollback, see Deployments." | remove | Under title, before Prerequisites |
| 4 | Have a Code Capsules account (sign up, open Personal Team) | prerequisite | Prerequisites |
| 5 | Have a Space | prerequisite | Prerequisites |
| 6 | Create the Docker Capsule first | prerequisite | Prerequisites |
| 7 | "Understand the pipeline": each build clones the branch, runs docker build, stores the image, deploys on success | remove | Manage your Docker builds, step 1 |
| 8 | Open Deploy and start a build from the dashboard | goal | Manage your Docker builds, step 2 |
| 9 | Turn on auto-deploy | goal | Manage your Docker builds, step 3 |
| 10 | Set Docker File and Docker Build Context on Config when the Dockerfile is not at the repository root | goal | Manage your Docker builds, step 4 (last step; no visible outcome) |
| 11 | "A Git repository must be linked before you can build." Private repositories need a connected version control account | prerequisite | Manage your Docker builds, paragraph after the list |
| 12 | Initial build starts automatically on creation; no manual action required | goal | Trigger a build > Initial build on creation |
| 13 | Open the Deploy tab | goal | Trigger a build > Manual build, step 1 |
| 14 | Click Build & Deploy, then confirm | goal | Trigger a build > Manual build, step 2 |
| 15 | Open the Builds tab to follow the build log | goal | Trigger a build > Manual build, step 3 |
| 16 | "Manual builds work regardless of the auto-deploy setting." | remove | Trigger a build > Manual build |
| 17 | Auto-deploy controls rebuilds on push and is enabled by default | remove | Trigger a build > Auto-deploy |
| 18 | On / Off behavior table | remove | Trigger a build > Auto-deploy |
| 19 | Toggle auto-deploy with the switch in Auto Build & Deploy on the Deploy tab | goal | Trigger a build > Auto-deploy |
| 20 | Capsule Source section shows the linked Repo and Branch | remove | Repository and branch |
| 21 | Click Edit to change repo or branch; saving starts a new build | remove | Repository and branch |
| 22 | To deploy an existing image, create a capsule with Container image | remove | Repository and branch |
| 23 | Set Docker File and Docker Build Context in Config; changing either starts a new build | goal | Dockerfile path and build context |
| 24 | See Docker File and Docker Build Context examples (link) | remove | Dockerfile path and build context |
| 25 | Five troubleshooting entries (build fails immediately, docker build errors, missing files in context, auto-deploy not triggering, app fails at runtime). Not labelled by Check 1 | troubleshooting | Troubleshooting |

Check 1 result: fail. Goal instructions 12-15, 19 and 23 sit outside `## Steps`. Instructions 7 (remove) and 11 (prerequisite) sit inside the steps section. The last step (10) does not say what the reader sees. The description does not state the goal.

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content | yes | fail | Goal steps outside steps (12-15, 19, 23); remove and prerequisite content inside steps (7, 11); last step has no outcome (10); description does not match goal (F1) |
| Check 2: Prerequisites | yes | fail | Git repository link requirement (item 11) missing from Prerequisites; 🛠️ card links to a how-to page, not a shared page; shared pages linked do not exist |
| Check 3: Links | yes | fail | `/docs/shared/create-an-account` and `/docs/shared/create-a-space` point to pages that do not exist (`docs/shared/` is absent). Other internal page links resolve: `git/deploy.md`, `deployments.md`, `logs.md`, `configure.md`, `container-requirements.md`. Image check: none |
| Check 4: Format and style | yes | fail | Rules R2, R3, R4, R5, R6, R8, R17, R20, R23, W1, W3, W4, W7, F1 fail |

### Check 4 checklist

Source rules are numbered by file: R = how_to_format.md, W = writing_style.md, F = FORMAT.MD. Line numbers are in brackets.

- R1 [HF 7] Built-in pieces only; no custom components, CSS, inline style, or other files: pass. Only DocCardList, numbered list, and plain `<details>` are used.
- R2 [HF 37] Sections exactly Title and description, Prerequisites, `## <Verb> your <Thing>`, Troubleshooting, in this order, and no others: fail. Extra: "## Trigger a build", "## Repository and branch", "## Dockerfile path and build context".
- R3 [HF 41] One or two sentences under the title that say what the reader will have at the end: fail. Text under title has three sentences: "When your Docker Capsule is deployed from Git ... then deploys it." / "This page covers how builds are triggered and configured." / "For build history, logs, and rollback, see Deployments."
- R4 [HF 67] Sentences under the title repeat the description and match the goal: fail. Text absent: no sentence repeats "Build a Docker Capsule from Git on Code Capsules: manual builds, auto-deploy on push ...".
- R5 [HF 68] Nothing else between the title and `## Prerequisites`: fail. Text: "For build history, logs, and rollback, see [Deployments](/products/docker-capsule/deployments/)."
- R6 [HF 70-73] Prerequisites is one DocCardList with one item per prerequisite: fail. One DocCardList exists, but the Git repository link requirement (item 11) has no item.
- R7 [HF 75] Item type is always 'link': pass.
- R8 [HF 75] href is a `/docs/shared/<page>` link, never the live site: fail. Text: `href: '/products/docker-capsule/git/deploy'` (Docker Capsule card, line 24) is not a shared page. The `/docs/shared/` links point to pages that do not exist.
- R9 [HF 76, WS 30] Label is one emoji then two to four words: pass. "👤 Code Capsules account", "📦 A Space", "🛠️ Docker Capsule".
- R10 [HF 77, WS 30] Description is one line saying what the reader does or finds: pass.
- R11 [HF 78, WS 31] Same emoji for the same prerequisite, from the emoji table: pass. 👤, 📦 and 🛠️ match table rows.
- R12 [HF 79] Prerequisites are not explained on the page: pass.
- R13 [HF 84] Steps heading is `## <Verb> your <Thing>`: pass. "## Manage your Docker builds".
- R14 [HF 85] Steps are one numbered list directly under the heading: pass.
- R15 [HF 86, WS 46-52] Each step has a bold title alone on its first line; no "Step N:": pass.
- R16 [HF 87] Each step description is one to three short sentences or a short bulleted list: pass.
- R17 [HF 88] Steps contain only actions needed to reach the goal: fail. Text: "1. **Understand the pipeline**" / "Each build clones your branch, runs `docker build` ... and deploys on success." This is explanation, not an action.
- R18 [HF 89] One action or screen per step; named screens in bold: pass. "Open **Deploy**", "**Config**".
- R19 [HF 90] No images, tips, or admonitions in steps: pass.
- R20 [HF 91] Last step ends with the reader seeing the goal: fail. Text: "4. **Fix Dockerfile paths**" / "Set **Docker File** and **Docker Build Context** on **Config** when the Dockerfile is not at the repository root." No visible outcome.
- R21 [HF 95] At least one troubleshooting entry: pass. Five entries.
- R22 [HF 96-97] Each entry is one `<details>` block with a one-line `<summary>`: pass.
- R23 [HF 98] Entry body is one or two sentences, cause then fix: fail. "Docker build errors" body has three sentences ("Read the full build log ...", "Verify the ... path ... in the **Config** tab.", "Test locally: `docker build ...`."). "Auto-deploy not triggering" body has three ("Verify auto-deploy has not been turned off.", "Confirm you pushed to the branch ...", "Check that no other build is already running.").
- R24 [HF 99] Blank line after `</summary>` and before `</details>`: pass.
- R25 [HF 65, WS 15] `import DocCardList` directly after frontmatter: pass.
- R26 [HF 66, WS 14] One `#` title: pass.
- W1 [WS 10] One page is one type; split a mixed page: fail. How-to steps sit with explanation and reference sections ("## Trigger a build" with the On/Off table, "## Repository and branch", "## Dockerfile path and build context").
- W2 [WS 13] Frontmatter has slug, title, description, sidebar_label, doc_version: drift: pass.
- W3 [WS 14] Title is followed by one or two sentences repeating the description: fail. Same text as R3 and R4.
- W4 [WS 16] Shared prerequisite pages live in `docs/shared/`, are linked, and their steps are not repeated: fail. `docs/shared/` does not exist. The Docker Capsule card links to a guide page.
- W5 [WS 19] Address the reader as "you"; steps are imperative: pass.
- W6 [WS 20] Short sentences, plain words; no "simply", "just", or "easy": pass.
- W7 [WS 21] UI labels in bold exactly as on screen: fail. Text: "Verify the [Docker File](...) path and [Docker Build Context](...) in the **Config** tab." and "Check the [Docker Build Context](...) in the **Config** tab". The field names are not bold.
- W8 [WS 22] Values typed or selected in code format: pass.
- W9 [WS 23] Controls named by what they say or do: pass.
- W10 [WS 24] UI frameworks not named: pass.
- W11 [WS 29] Prerequisites, Next steps and Related are DocCardList, not bullets: pass.
- W12 [WS 45] Cards have a link; things with no link go in one sentence under the cards: pass.
- W13 [WS 53-62] Troubleshooting is plain collapsed `<details>` with no style prop: pass.
- W14 [WS 65] Internal links use the docs path, never the live product site: pass. No live-site links found. Path format is covered by Check 3.
- W15 [WS 66] Link text says where the link goes, never "here": pass.
- W16 [WS 67] No screenshots or images: pass.
- F1 [FORMAT 126] Description matches the goal: fail. Frontmatter description "Build a Docker Capsule from Git on Code Capsules: manual builds, auto-deploy on push, Dockerfile path and build context, and fixing failed builds." does not say what the reader sees at the end.
- F2 [FORMAT 127] Frontmatter present for every key the template lists: pass.

## Tickets

### builds-1
- **ID**: builds-1
- **Type**: Add doc type
- **Title**: Add doc_type to the frontmatter
- **Problem**: The frontmatter (lines 1-8) has no `doc_type`.
- **Rule**: FORMAT.MD, "Doc type frontmatter"
- **Change**: Add `doc_type: how-to` to the frontmatter.
- **Done when**: The frontmatter contains `doc_type: how-to`.

### builds-2
- **ID**: builds-2
- **Type**: Wrong doc type
- **Title**: Split the explanation and reference content out of the how-to
- **Problem**: The page mixes how-to steps with explanation and reference: "## Trigger a build" (including "### Auto-deploy" and the On/Off table), "## Repository and branch", "## Dockerfile path and build context".
- **Rule**: FORMAT.MD Step 1; writing_style.md, "One page is one type."
- **Change**: Keep builds.md as the how-to with the four how-to sections. Move the pipeline and "how builds are triggered" explanation into a new Explanation page (proposed path `docs/products/docker-capsule/git/how-builds-work.md`), following explanation_format.md. Move the On/Off table as in builds-3.
- **Done when**: builds.md has only the four how-to sections, and the new Explanation page has Overview, Why it matters, How it works, When to use it, and Related.

### builds-3
- **ID**: builds-3
- **Type**: Move to another doc
- **Title**: Move the auto-deploy setting values to a Reference page
- **Problem**: "## Trigger a build" > "### Auto-deploy" has a table of values: **On** (default) and **Off**.
- **Rule**: FORMAT.MD Check 1 (list of values belongs in a Reference page); writing_style.md, "One page is one type."
- **Change**: Create a Reference page (proposed path `docs/products/docker-capsule/git/build-settings.md`) with an Overview stating that auto-deploy is on by default, a subject section "Auto-deploy" with the table, and Related cards linking builds.md and the Explanation page. Remove the table from builds.md.
- **Done when**: The table is on the Reference page, builds.md has no table, and the Reference page's Related has two to five cards that resolve.

### builds-4
- **ID**: builds-4
- **Type**: Remove content
- **Title**: Delete the content labelled remove
- **Problem**: Content labelled remove in the content list: items 1, 2, 3, 7, 16, 17, 18, 20, 21, 22, 24.
- **Rule**: FORMAT.MD Check 1 (remove); how_to_format.md, "Converting an existing guide" (other guide links, explanations removed).
- **Change**: Delete items 1, 2 and 3 (intro lines, including the Deployments link). Delete step 1 "Understand the pipeline" (its content moves per builds-2). Delete items 16-18 and 20-22 and item 24 (the Docker File example link). Keep the Troubleshooting entries.
- **Done when**: None of the listed text remains in builds.md.

### builds-5
- **ID**: builds-5
- **Type**: Move to prerequisites
- **Title**: Move the Git repository requirement to Prerequisites
- **Problem**: Under "## Manage your Docker builds", after the list: "A Git repository must be linked before you can build. Private repositories are supported when your version control account has been connected to Code Capsules."
- **Rule**: how_to_format.md, Prerequisites (one card for each prerequisite); FORMAT.MD Check 2.
- **Change**: Remove the paragraph from the steps area. Add a card to `## Prerequisites`: `{type: 'link', href: '/docs/shared/connect-a-git-provider', label: '🔌 Git provider connected', description: 'Connect the account that holds your repository.'}`. Create the shared page (see shared-connect-a-git-provider).
- **Done when**: The card is in the DocCardList, the paragraph is gone from the steps, and the card's link resolves.

### builds-6
- **ID**: builds-6
- **Type**: Missing goal step
- **Title**: Put the goal steps in the steps list and end on the build in progress
- **Problem**: Goal instructions sit outside "## Steps" (content list items 12-15, 19, 23). The last step "**Fix Dockerfile paths**" ends without a visible outcome.
- **Rule**: how_to_format.md, Steps: "Steps contain only the actions needed to reach the goal" and "The last step must end with the reader seeing the goal."; FORMAT.MD Check 1, How-to goal steps.
- **Change**: Put the goal steps in one numbered list under "## Manage your Docker builds" (see proposed outline). The last step must say the reader sees the new build in progress in the **Builds** tab.
- **Done when**: Every goal instruction is inside the steps, and the last step names the **Builds** tab and the build in progress.

### builds-7
- **ID**: builds-7
- **Type**: Format fix
- **Title**: Fix the format of builds.md
- **Problem**: See Check results R2, R3, R4, R5, R6, R8, R17, R20, R23, W3, W4, W7, F1.
- **Rule**: how_to_format.md; writing_style.md; FORMAT.MD "Description matches the goal".
- **Change**:
  - [ ] Replace the paragraph under the title with one sentence that repeats the description (R3, R4, W3, R5).
  - [ ] Rewrite the frontmatter description to say the reader sees a new build start from the repository when a build is triggered (F1).
  - [ ] Remove "## Trigger a build", "## Repository and branch" and "## Dockerfile path and build context" once their content is moved (R2).
  - [ ] Change the Docker Capsule card href from `/products/docker-capsule/git/deploy` to `/docs/shared/create-a-docker-capsule` (R8, W4). Ticket: shared-create-a-docker-capsule.
  - [ ] Put every card's href on a page in `docs/shared/` (R8, W4).
  - [ ] Make "Docker File" and "Docker Build Context" bold where they name UI fields in the Troubleshooting entries (W7).
  - [ ] Cut "Docker build errors" and "Auto-deploy not triggering" bodies to one or two sentences (R23).
  - [ ] Confirm the steps section has no explanation step and the last step shows the build in progress (R17, R20; see builds-6).
- **Done when**: A re-run marks R2, R3, R4, R5, R6, R8, R17, R20, R23, W1, W3, W4, W7 and F1 pass, with no new failures.

### builds-8
- **ID**: shared-create-an-account
- **Type**: Shared page
- **Title**: Create the shared account page
- **Problem**: builds.md card `'/docs/shared/create-an-account'` (👤 Code Capsules account) links to a page that does not exist. `docs/shared/` is absent.
- **Rule**: how_to_format.md, Prerequisites (link to a shared page in docs/shared/); FORMAT.MD Check 2.
- **Change**: Create `docs/shared/create-an-account.md`. Outline: sign up for Code Capsules and open your Personal Team (from the card description "Sign up and open your Personal Team.").
- **Done when**: `docs/shared/create-an-account.md` exists and the card link resolves.

### builds-9
- **ID**: shared-create-a-space
- **Type**: Shared page
- **Title**: Create the shared Space page
- **Problem**: builds.md card `'/docs/shared/create-a-space'` (📦 A Space) links to a page that does not exist.
- **Rule**: how_to_format.md, Prerequisites; FORMAT.MD Check 2.
- **Change**: Create `docs/shared/create-a-space.md`. Outline: create a Space to deploy into (from the card description "Create a Space to deploy into.").
- **Done when**: `docs/shared/create-a-space.md` exists and the card link resolves.

### builds-10
- **ID**: shared-connect-a-git-provider
- **Type**: Shared page
- **Title**: Create the shared Git provider page
- **Problem**: The Git repository requirement (builds.md, paragraph after the steps list) has no shared page to link.
- **Rule**: how_to_format.md, Prerequisites; FORMAT.MD Check 2.
- **Change**: Create `docs/shared/connect-a-git-provider.md`. Outline: connect the version control account that holds your repository, so Code Capsules can build it, including private repositories (from the paragraph "Private repositories are supported when your version control account has been connected to Code Capsules").
- **Done when**: `docs/shared/connect-a-git-provider.md` exists and the card in builds.md resolves.

### builds-11
- **ID**: shared-create-a-docker-capsule
- **Type**: Shared page
- **Title**: Create the shared Docker Capsule prerequisite page
- **Problem**: The 🛠️ Docker Capsule card links to `/products/docker-capsule/git/deploy`, a guide page, not a shared page. how_to_format.md says a How-to guide links prerequisites to `docs/shared/`.
- **Rule**: how_to_format.md, Prerequisites (`href` is the shared page); writing_style.md, "Every doc" (shared prerequisite pages live in docs/shared/).
- **Change**: Create `docs/shared/create-a-docker-capsule.md` with a short outline: create a Docker Capsule deployed from a Git repository, and what the reader has at the end. Link to `/products/docker-capsule/git/deploy` for the full steps rather than repeating them.
- **Done when**: `docs/shared/create-a-docker-capsule.md` exists, the builds.md card links to it, and it links to the deploy guide.

Note on broken links: the two `/docs/shared/` links (builds-8, builds-9) and the new links in builds-10 and builds-11 are resolved by the shared page tickets. No separate Broken link ticket is raised.

## Proposed outline

# Build and Auto-Deploy Your Dockerfile From Git
- One sentence repeating the description, stating the new build that starts from the repository when a build is triggered.

## Prerequisites
- One DocCardList:
  - 👤 Code Capsules account, `/docs/shared/create-an-account`
  - 📦 A Space, `/docs/shared/create-a-space`
  - 🔌 Git provider connected, `/docs/shared/connect-a-git-provider`
  - 🛠️ Docker Capsule, `/docs/shared/create-a-docker-capsule`

## Manage your Docker builds
1. **Enable auto-deploy**: on **Deploy**, turn on **Auto Build & Deploy**.
2. **Trigger a manual build**: click **Build & Deploy**, then confirm.
3. **Set the Docker File path**: only when the Dockerfile is not at the repository root, set **Docker File** and **Docker Build Context** on **Config**.
4. **Check the build**: open **Builds**. The new build from your repository is in progress.

## Troubleshooting
- Five `<details>` entries, each with a one-line summary and a body of one or two sentences. The Explanation and Reference content from builds-2 and builds-3 is linked from the new pages, not from this how-to.

## Next
- Ticket builds-7 lists every fix. Shared page tickets (shared-create-an-account, shared-create-a-space, shared-connect-a-git-provider, shared-create-a-docker-capsule) should be picked up first, since Check 2 cannot pass until they exist.
