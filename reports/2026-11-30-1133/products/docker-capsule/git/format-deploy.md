# Format report: deploy.md

| Field | Value |
|---|---|
| Run timestamp | 2026-11-30-1133 |
| Doc file | docs/products/docker-capsule/git/deploy.md |
| Doc type | how-to (frontmatter has no `doc_type`; decided from the page structure) |
| Template used | formats/how_to_format.md |
| Feature and goal | Deploy a Dockerfile From Git (GOAL: Expect to see capsule building in builds tab) |
| Format check | **fail** |

## Content list

Labels: `goal`, `prerequisite`, `remove`. Troubleshooting entries are allowed outside Steps and are listed for completeness.

1. Intro sentence "Deploy from Git when Code Capsules should build your image from the repository `Dockerfile`." Under the `#` title. Label: `remove` (background, not needed for the goal).
2. Intro sentence "For a pre-built image, see Deploy an existing image." Under the `#` title. Label: `remove` (link to another guide).
3. Code Capsules account. Under `## Prerequisites`. Label: `prerequisite`.
4. A Space. Under `## Prerequisites`. Label: `prerequisite`.
5. GitHub connected. Under `## Prerequisites`. Label: `prerequisite`.
6. Container requirements. Under `## Prerequisites`. Label: `prerequisite`.
7. Step 1, Open the capsule wizard ("Open your Space. Click + and select New Capsule."). Under `## Deploy your Docker capsule from Git`. Label: `goal`.
8. Step 2, Choose Docker Capsule. Under `## Deploy your Docker capsule from Git`. Label: `goal`.
9. Step 3, Choose plan. Under `## Deploy your Docker capsule from Git`. Label: `goal`.
10. Step 4, Select Git source. Under `## Deploy your Docker capsule from Git`. Label: `goal`.
11. Step 5, Set build paths. Under `## Deploy your Docker capsule from Git`. Label: `goal`.
12. Step 6, Create and build ("Code Capsules links the repo, assigns a hostname, and starts the first build on Builds."). Under `## Deploy your Docker capsule from Git`. Label: `goal` (the goal is reached here).
13. Step 7, "Open the capsule URL on Details." Under `## Deploy your Docker capsule from Git`. Label: `remove` (after the goal).
14. Step 7, "Tune Builds & Auto-deploy and Deployments." (two links to other guides). Under `## Deploy your Docker capsule from Git`. Label: `remove`.
15. Step 7, "Example tutorials" (four links to other guides). Under `## Deploy your Docker capsule from Git`. Label: `remove`.
16. Troubleshooting, "The build fails immediately" (cause and fix). Under `## Troubleshooting`. Not a Check 1 label; allowed outside Steps.
17. Troubleshooting, "Changes did not save" (fix). Under `## Troubleshooting`. Not a Check 1 label; allowed outside Steps.

## Check results

| Check | Applies to how-to | Status | Reason |
|---|---|---|---|
| Step 1: Doc type | yes | pass | Page structure matches how-to. `doc_type` is missing, so an Add doc type ticket is raised (see deploy-1). |
| Check 1: Content | yes | fail | Items 13 to 15 are labelled `remove` and sit inside `## Deploy your Docker capsule from Git`. The last step (Step 7) does not show the reader the goal. Items 1 and 2 are `remove` and sit under the title. |
| Check 2: Prerequisites | yes | fail | Card 6 (Container requirements) links to `/products/docker-capsule/container-requirements`, which is not a page in `docs/shared/`. Cards 3, 4 and 5 link to `/docs/shared/` pages that do not exist (`docs/shared/` is absent). |
| Check 3: Links | yes | fail | `/docs/shared/create-an-account`, `/docs/shared/create-a-space` and `/docs/shared/configure-git-for-code-capsules` do not exist. Four tutorial links (`/backend/docker/flask-docker-app/`, `/backend/docker/docker-php-app/`, `/backend/docker/docker-laravel-app/`, `/backend/docker/caddy-docker-site/`) do not exist (`docs/backend/` is absent). The links to `/products/docker-capsule/image/deploy/`, `/products/docker-capsule/git/builds/`, `/products/docker-capsule/deployments/` and `/products/docker-capsule/container-requirements/` match files in `docs/`. Images: none. |
| Check 4: Format and style | yes | fail | Rules R5, R10, R18, R19 and R22 fail. Full checklist below. |

### Check 4 checklist

Sources: `how_to_format.md` (H) and `writing_style.md` (W). Quotes are from the doc.

- R1 (H, Built-in pieces only): pass. Uses `DocCardList` and `<details>`. No `style` props, custom components or CSS.
- R2 (H, Sections): pass. Headings in order: `## Prerequisites`, `## Deploy your Docker capsule from Git`, `## Troubleshooting`. No extra sections.
- R3 (H, Title and description): pass. One `#` title: "# Deploy Your Dockerfile From a Git Repository".
- R4 (H, Title and description): pass. Frontmatter is followed by `import DocCardList from '@theme/DocCardList';`.
- R5 (H, Title and description; W, Every doc): fail. Template line: "Directly under the title, one or two sentences repeat the description." Doc text under the title is "Deploy from Git when Code Capsules should build your image from the repository `Dockerfile`. For a pre-built image, see [Deploy an existing image]." The description is "Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the first build is running on the Deploy tab Builds section." The two are not the same. Also fails "Nothing else goes between the title and `## Prerequisites`", because the second sentence links to another guide.
- R6 (H, Title and description): pass. The description states the first build running on Builds, which does not contradict the goal line.
- R7 (W, Every doc, frontmatter keys): pass. `slug`, `title`, `description`, `sidebar_label` and `doc_version: drift` are present and non-empty.
- R8 (W, Page pieces: import DocCardList directly after frontmatter): pass.
- R9 (H, Prerequisites: one `DocCardList`, `type: 'link'`): pass.
- R10 (H, Prerequisites: href is a shared page `/docs/shared/<page>`): fail. Card 6 has `href: '/products/docker-capsule/container-requirements'`. Cards 3 to 5 use `/docs/shared/`.
- R11 (H, Prerequisites: label is one emoji then two to four words; W, card title two to five words): pass. Labels are two or three words after the emoji.
- R12 (H, Prerequisites: description is one line): pass.
- R13 (H, Prerequisites: prerequisites are not explained on the page): pass.
- R14 (H, Steps: heading `## <Verb> your <Thing>`): pass. "## Deploy your Docker capsule from Git".
- R15 (H, Steps: one numbered list directly under the heading): pass.
- R16 (H and W, Steps: bold title alone on its first line; no "Step N:"): pass.
- R17 (H, Steps: description is one to three short sentences): pass. Sentence counts: Steps 1 to 6 have 1 or 2 sentences each. Step 7 has 3 sentences.
- R18 (H, Steps: contain only actions needed to reach the goal): fail. Step 7 has "Open the capsule URL on **Details**.", the Builds & Auto-deploy and Deployments links, and the Example tutorials links. None is needed to reach the goal.
- R19 (H, Steps: each step is one action or one screen): fail. Step 7 "Verify and continue" combines a check on Details, two tuning links and four tutorial links.
- R20 (H, Steps: a screen with a visible name is named in bold): pass. "**Details**", "**Builds**", "**Source**", "**Plan**", "**Deploy**" are bold.
- R21 (H, Steps: no images, tips or admonitions): pass.
- R22 (H, Steps: the last step ends with the reader seeing the goal): fail. Step 7 is last, and its text is about Details, tuning links and tutorials. The goal is reached in Step 6 ("starts the first build on **Builds**").
- R23 (H, Troubleshooting: at least one entry): pass. Two entries.
- R24 (H, Troubleshooting: each entry is one `<details>` block, one-line summary, body of one or two sentences, blank lines around the body): pass.
- R25 (W, Words: address the reader as "you", steps in the imperative): pass.
- R26 (W, Words: no "simply", "just" or "easy"): pass. Text absent.
- R27 (W, Words: UI labels in bold): pass.
- R28 (W, Words: do not name UI frameworks): pass.
- R29 (W, Page pieces: cards for lists of links, not bullets): pass.
- R30 (W, Page pieces: card description is one line): pass.
- R31 (W, Links and images: link text never "here"): pass.
- R32 (W, Links and images: internal links use the docs path, never the live product site): pass. All links are internal paths.
- R33 (W, Links and images: no screenshots or images): pass.
- R34 (W, Every doc: shared prerequisite pages are linked, not repeated): pass. No shared steps are repeated on the page.
- R35 (W, Words: values the reader types in code format): pass. No typed values.

Card emoji are not checked, per FORMAT.MD.

Notes: `docs/shared/` does not exist in the repo, so no existing Shared page ticket could be matched. `reports/` was not read, as the run instructions required, so the Check 2 step of looking for existing Shared page tickets was not done. Shared page tickets below are raised as new.

## Tickets

### deploy-1: Add doc type
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to the frontmatter.
- **Problem:** The frontmatter has `slug`, `title`, `description`, `sidebar_label` and `doc_version` but no `doc_type`.
- **Rule:** FORMAT.MD, "Doc type frontmatter" (allowed values: `how-to`, `tutorial`, `reference`, `explanation`).
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### deploy-2: Format fix
- **Type:** Format fix
- **Title:** Bring the intro, the Prerequisites card and the last step into line with `how_to_format.md`.
- **Problem:** See R5, R10, R18, R19 and R22 in the checklist above.
- **Rule:** `how_to_format.md`, Title and description; Prerequisites; Steps.
- **Change:**
  - [ ] Replace the intro under the `#` title with one or two sentences that repeat the description: "Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the first build is running on the Deploy tab Builds section." (Remove the second sentence, as deploy-3 covers.)
  - [ ] Change the Container requirements card href to a shared page, as in shared-container-requirements. Its `href` becomes `/docs/shared/container-requirements`.
  - [ ] Remove Step 7's content as deploy-3 describes, so the last step ends with the first build on **Builds**.
- **Done when:** The title is followed directly by the repeated description, then `## Prerequisites`. Every card href is `/docs/shared/<page>`. The last step ends with the reader seeing the build on **Builds**.

### deploy-3: Remove content
- **Type:** Remove content
- **Title:** Delete the post-goal steps, tuning links and tutorial links.
- **Problem:** Under `## Deploy your Docker capsule from Git`, Step 7 "Verify and continue" reads: "Open the capsule URL on **Details**. Tune [Builds & Auto-deploy] and [Deployments]. Example tutorials: [Flask Docker App], [Docker PHP App], [Docker Laravel App], [Caddy Docker Site]." The intro under the title reads: "For a pre-built image, see [Deploy an existing image]."
- **Rule:** `how_to_format.md`, Steps (only goal actions) and Layout ("Other guides links ... removed"); Check 1 labels `remove`.
- **Change:** Delete Step 7 entirely. Delete the sentence "For a pre-built image, see [Deploy an existing image]." under the title.
- **Done when:** The steps end at Step 6, and the text under the title has no link to another guide.

### deploy-4: Broken link
- **Type:** Broken link
- **Title:** Fix or remove the four tutorial links that point to pages that do not exist.
- **Problem:** Step 7 links to `/backend/docker/flask-docker-app/`, `/backend/docker/docker-php-app/`, `/backend/docker/docker-laravel-app/` and `/backend/docker/caddy-docker-site/`. None of these files exists under `docs/`.
- **Rule:** FORMAT.MD, Check 3 (Links).
- **Change:** Remove the four links. This is done by deploy-3, so no separate edit is needed if deploy-3 is done.
- **Done when:** No link in the doc points to a path with no file under `docs/`.

### shared-create-an-account
- **Type:** Shared page
- **Title:** Create the shared page for creating a Code Capsules account.
- **Problem:** Card "Code Capsules account" links to `/docs/shared/create-an-account`. The file does not exist. `docs/shared/` does not exist.
- **Rule:** FORMAT.MD, Check 2 and Check 3; `how_to_format.md`, Prerequisites.
- **Change:** Create `docs/shared/create-an-account.md` with slug `/shared/create-an-account`. Outline, from the card text: sign up for a Code Capsules account, and open your Personal Team.
- **Done when:** The file exists, its slug is `/shared/create-an-account`, and the link in deploy.md resolves.

### shared-create-a-space
- **Type:** Shared page
- **Title:** Create the shared page for creating a Space.
- **Problem:** Card "A Space" links to `/docs/shared/create-a-space`. The file does not exist.
- **Rule:** FORMAT.MD, Check 2 and Check 3; `how_to_format.md`, Prerequisites.
- **Change:** Create `docs/shared/create-a-space.md` with slug `/shared/create-a-space`. Outline, from the card text: create a Space to deploy into.
- **Done when:** The file exists, its slug is `/shared/create-a-space`, and the link in deploy.md resolves.

### shared-configure-git-for-code-capsules
- **Type:** Shared page
- **Title:** Create the shared page for connecting GitHub.
- **Problem:** Card "GitHub connected" links to `/docs/shared/configure-git-for-code-capsules`. The file does not exist.
- **Rule:** FORMAT.MD, Check 2 and Check 3; `how_to_format.md`, Prerequisites.
- **Change:** Create `docs/shared/configure-git-for-code-capsules.md` with slug `/shared/configure-git-for-code-capsules`. Outline, from the card text: link GitHub so repos appear in the wizard.
- **Done when:** The file exists, its slug is `/shared/configure-git-for-code-capsules`, and the link in deploy.md resolves.

### shared-container-requirements
- **Type:** Shared page
- **Title:** Create a shared page for container requirements.
- **Problem:** Card "Container requirements" links to `/products/docker-capsule/container-requirements`, which is not in `docs/shared/`.
- **Rule:** `how_to_format.md`, Prerequisites (href is a shared page in `docs/shared/`); FORMAT.MD, Check 2.
- **Change:** Create `docs/shared/container-requirements.md` with slug `/shared/container-requirements`. Outline, from the card text: the container must listen on port, bind to 0.0.0.0, and define CMD. Link the existing Reference page from it.
- **Done when:** The file exists, its slug is `/shared/container-requirements`, and the card in deploy.md links to it.

## Proposed outline

- `# Deploy Your Dockerfile From a Git Repository`
- Repeated description: "Deploy a Docker Capsule from a Dockerfile in Git. When you finish, the first build is running on the Deploy tab Builds section."
- `## Prerequisites`: one card each for Code Capsules account (`/docs/shared/create-an-account`), A Space (`/docs/shared/create-a-space`), GitHub connected (`/docs/shared/configure-git-for-code-capsules`), Container requirements (`/docs/shared/container-requirements`).
- `## Deploy your Docker capsule from Git`: numbered steps.
  1. **Open the capsule wizard**
  2. **Choose Docker Capsule**
  3. **Choose plan**
  4. **Select Git source**
  5. **Set build paths**
  6. **Create and build**, ending with the first build on **Builds**.
- `## Troubleshooting`: "The build fails immediately" and "Changes did not save" entries, as written.
