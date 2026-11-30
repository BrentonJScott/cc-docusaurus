# Format report: docs/frontend/next.js.md

- **Run timestamp:** 2026-11-30-1133
- **Doc file:** `docs/frontend/next.js.md`
- **Doc type:** How-to guide (missing `doc_type`, see next.js-1)
- **Template used:** `formats/how_to_format.md` (rules from `formats/writing_style.md` also applied)
- **Feature and goal:** Host a Next.js Application (GOAL: Expect to see the first build in progress on the Deploy tab Builds section). Goal taken from the run brief, not re-read from `DOCUMENTED_FEATURES.md`.
- **Format check:** fail

## Content list

Labels per `FORMAT.MD` Check 1 (How-to guide: `goal`, `prerequisite`, `remove`). Troubleshooting entries are a required template section outside `## Steps`, so they are labelled as troubleshooting and are not `remove`.

1. Description sentence "Deploy a server-rendered Next.js application on Code Capsules." (under `# Host Your Next.js Application`): goal
2. Description sentence "When you finish, the first build is in progress on the **Deploy** tab **Builds** section." (under the title): goal (end state)
3. Card "Code Capsules account": sign up and open your Personal Team (under `## Prerequisites`): prerequisite
4. Card "Fork demo-nextjs": fork `codecapsules-io/demo-nextjs` on GitHub (under `## Prerequisites`): prerequisite
5. Card "A Space": create a Space to deploy into (under `## Prerequisites`): prerequisite
6. Card "GitHub connected": link GitHub so the fork appears in the wizard (under `## Prerequisites`): prerequisite
7. Step 1, **Open the capsule wizard**: open the Space, click the yellow **+**, select **New Capsule** (under `## Deploy your Next.js app`): goal
8. Step 2, **Choose capsule details**: choose **Backend Capsule**, your Team, your Space, click **Next** (under `## Deploy your Next.js app`): goal
9. Step 3, **Choose a plan**: select **Free**, click **Next** (under `## Deploy your Next.js app`): goal
10. Step 4, **Connect the repository**: select the Git Repository `codecapsules-io/demo-nextjs` and branch `main`, click **Next** (under `## Deploy your Next.js app`): goal
11. Step 5, **Set run command**: leave **Run Command** empty, click **Build & Deploy** (under `## Deploy your Next.js app`): goal
12. Step 6, **Check the build**: open **Builds** on the capsule **Deploy** tab; the first build is in progress or queued (under `## Deploy your Next.js app`): goal (last step, reaches the goal)
13. Troubleshooting entry "The Git Repository dropdown is empty": connect GitHub and confirm the fork is listed (under `## Troubleshooting`): troubleshooting (required section, not a step)
14. Troubleshooting entry "You need a static Next.js export instead of a server": points to a static deploy page (under `## Troubleshooting`): troubleshooting (required section, not a step)

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content (goal steps) | yes | pass | No `goal` instruction outside `## Steps`. No `prerequisite` or `remove` instruction inside `## Steps`. Step 6 ends with the reader seeing the first build in progress, which matches the goal. `## Goal` not present, so no mismatch. |
| Check 2: Prerequisites | yes | fail | All four prerequisites are listed as cards. The four `/docs/shared/` targets do not exist under `docs/` (there is no `docs/shared/` folder), so the prerequisites cannot pass until the shared pages exist. Tickets shared-create-an-account, shared-fork-a-demo-repo, shared-create-a-space, shared-configure-git-for-code-capsules. |
| Check 3: Links | yes | fail | Four `/docs/shared/...` targets missing (see Check 2 tickets). Troubleshooting link `/products/frontend-capsule/static/deploy/` has no matching page under `docs/` and does not use the `/docs/` path (next.js-2, next.js-3). No images in the doc. |
| Check 4: Format and style | yes | fail | Rule R43 fails (see checklist). All other rules pass. |

Note on dedupe: `FORMAT.MD` asks to check `reports/` and open pull requests for existing shared page tickets. This run was told not to read `reports/`, so that check was not done. Open pull requests were not checked either. If a ticket for one of these shared pages already exists, reference it instead of the new one.

### Check 4 checklist

Rules are taken from `how_to_format.md` (R1 to R27) and `writing_style.md` (R28 to R46). Each line gives pass or fail and the text that decided it.

**how_to_format.md**

- R1 (built-in pieces only, no custom components, CSS, `style` props, or files): pass. No custom components. Troubleshooting uses plain `<details>` with no `style`.
- R2 (`import DocCardList from '@theme/DocCardList';` directly after frontmatter): pass. Line 11.
- R3 (one `#` title): pass. `# Host Your Next.js Application`.
- R4 (one or two sentences under the title repeat the description, and match the goal): pass. Same two sentences as the description; the end state matches the goal.
- R5 (nothing between title and `## Prerequisites` except the intro sentences): pass.
- R6 (sections in order, no others: Prerequisites, `## <Verb> your <Thing>`, Troubleshooting): pass. Order is Prerequisites, Deploy your Next.js app, Troubleshooting.
- R7 (no Goal, Screenshots, Setup, Next steps, or Video sections): pass. Text absent.
- R8 (Prerequisites is one `DocCardList`, one item per prerequisite): pass. One list with four items.
- R9 (`type: 'link'`): pass. All four items.
- R10 (`href` is `/docs/shared/<page>`, not the live product site): pass. All four `href` values use `/docs/shared/`. Missing targets are a Check 2 and 3 matter, not R10.
- R11 (`label` is one emoji then two to four words): pass. "Code Capsules account" (3), "Fork demo-nextjs" (2), "A Space" (2), "GitHub connected" (2).
- R12 (`description` is one line): pass. All four.
- R13 (same emoji for the same prerequisite, from the writing_style table): pass. 👤, 🍴, 📦, 🔌 are in the table.
- R14 (prerequisites not explained on the guide page): pass. Descriptions are one line each.
- R15 (steps heading is `## <Verb> your <Thing>`): pass. `## Deploy your Next.js app`.
- R16 (steps are one numbered list directly under the heading): pass.
- R17 (each step has a bold title alone on its first line, then a description): pass. Steps 1 to 6.
- R18 (no "Step N:" text): pass. Text absent.
- R19 (description is one to three short sentences, or a short bulleted list): pass. Each step has two sentences.
- R20 (steps contain only actions needed for the goal): pass.
- R21 (each step is one action or one screen; visible page names in bold): pass. Steps name **Capsule Details**, **Plan**, **Configure**, **Deploy**, **Builds** in bold.
- R22 (no images, tips, or admonitions in steps): pass. Text absent.
- R23 (last step ends with the reader seeing the goal): pass. "The first build is in progress or queued."
- R24 (Troubleshooting has at least one entry): pass. Two entries.
- R25 (each entry is one `<details>` block with a one-line `<summary>`): pass.
- R26 (body is one or two sentences, cause then fix): pass. Both entries have two sentences.
- R27 (blank line after `</summary>` and before `</details>`): pass.

**writing_style.md**

- R28 (frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`): pass. All present. `doc_type` is absent, which is the separate Add doc type ticket.
- R29 (pages that use cards import `DocCardList` between frontmatter and title): pass. Line 11.
- R30 (shared prerequisite pages live in `docs/shared/`, are linked, and their steps are not repeated): pass. The doc links to them and repeats no steps. The missing pages are a content gap for Check 2, not a Format fix.
- R31 (address the reader as "you"; steps in the imperative): pass.
- R32 (short sentences and plain words; no "simply", "just", "easy"): pass. Text absent.
- R33 (UI labels in bold, as they appear on screen): pass. The Troubleshooting summary "The Git Repository dropdown is empty" has an unbolded label, but it is symptom text, not an instruction. Doubtful, so pass.
- R34 (values the reader types or selects in code format): pass. `codecapsules-io/demo-nextjs` and `main` are in code format. On-screen options such as **Free** and **Backend Capsule** are treated as UI labels in bold.
- R35 (UI controls named by what they say or do, not colour or position alone): pass. "the yellow **+**" names the control by its label as well as colour.
- R36 (do not name UI frameworks): pass.
- R37 (lists of links are `DocCardList` cards, not bullets): pass.
- R38 (card titles are two to five words): pass.
- R39 (card descriptions are one line): pass.
- R40 (card emoji from the table): pass. 👤, 🍴, 📦, 🔌.
- R41 (numbered steps: bold title alone on the first line, blank line, then the description; no "Step N:"): pass.
- R42 (troubleshooting entries are plain `<details>` with a `<summary>`, no `style` prop): pass.
- R43 (internal links use the docs path, such as `/docs/shared/create-an-account`, never the live product site): fail. Troubleshooting entry 2 links to `/products/frontend-capsule/static/deploy/`, which lacks the `/docs/` prefix. Ticket next.js-2.
- R44 (link text says where the link goes, never "here"): pass. "Configure Git for Code Capsules", "Deploy a Static Frontend".
- R45 (no screenshots or other images): pass. Text absent.

Numbering note: the checklist above runs R1 to R45. R43 is the link-path rule, and it is the only failing rule.

## Tickets

### next.js-1: Add doc type
- **ID:** next.js-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to the frontmatter.
- **Problem:** The frontmatter at lines 1 to 9 has `slug`, `description`, `title`, `sidebar_label`, and `doc_version`, but no `doc_type`.
- **Rule:** `FORMAT.MD`, Step 1 and "Doc type frontmatter".
- **Change:** Add `doc_type: how-to` to the frontmatter block.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### next.js-2: Use the docs path for the static deploy link
- **ID:** next.js-2
- **Type:** Format fix
- **Title:** Change the static deploy link to the `/docs/` path.
- **Problem:** Troubleshooting entry "You need a static Next.js export instead of a server" links to `/products/frontend-capsule/static/deploy/`. The path has no `/docs/` prefix.
- **Rule:** `writing_style.md`, Links and images: "Internal links use the docs path, such as `/docs/shared/create-an-account`, never a URL on the live product site." Also `FORMAT.MD` Check 4, R43.
- **Change:** Change the link target to the `/docs/` form of the page path. Whether the target exists is covered by next.js-3.
- **Done when:** The link starts with `/docs/`, and next.js-3 is done.

### next.js-3: Fix the broken static deploy link
- **ID:** next.js-3
- **Type:** Broken link
- **Title:** Point the static export entry at a page that exists in `docs/`.
- **Problem:** `/products/frontend-capsule/static/deploy/` has no matching file under `docs/`. The text reads "See [Deploy a Static Frontend](/products/frontend-capsule/static/deploy/)."
- **Rule:** `FORMAT.MD` Check 3 (Links): an internal link must point to a page that exists in `docs/`.
- **Change:** Either point the link at an existing `docs/` page that covers static deployment, or create that page at `docs/products/frontend-capsule/static/deploy.md` with an outline covering how to deploy a Next.js static export to a Frontend Capsule with static hosting, then link it with its `/docs/` path.
- **Done when:** The link target resolves to a file under `docs/`, and the link starts with `/docs/`.

### shared-create-an-account
- **ID:** shared-create-an-account
- **Type:** Shared page
- **Title:** Create the shared account page.
- **Problem:** The prerequisite card "👤 Code Capsules account" links to `/docs/shared/create-an-account`. `docs/shared/` does not exist.
- **Rule:** `how_to_format.md`, Prerequisites: each prerequisite links to a shared page in `docs/shared/`. Check 2.
- **Change:** Create `docs/shared/create-an-account.md`. Cover signing up for Code Capsules and opening your Personal Team, which is what this guide's card description says.
- **Done when:** The file exists and the link from `docs/frontend/next.js.md` resolves.

### shared-fork-a-demo-repo
- **ID:** shared-fork-a-demo-repo
- **Type:** Shared page
- **Title:** Create the shared fork page.
- **Problem:** The card "🍴 Fork demo-nextjs" links to `/docs/shared/fork-a-demo-repo`. `docs/shared/` does not exist.
- **Rule:** `how_to_format.md`, Prerequisites. Check 2.
- **Change:** Create `docs/shared/fork-a-demo-repo.md`. Cover forking `codecapsules-io/demo-nextjs` on GitHub.
- **Done when:** The file exists and the link resolves.

### shared-create-a-space
- **ID:** shared-create-a-space
- **Type:** Shared page
- **Title:** Create the shared Space page.
- **Problem:** The card "📦 A Space" links to `/docs/shared/create-a-space`. `docs/shared/` does not exist.
- **Rule:** `how_to_format.md`, Prerequisites. Check 2.
- **Change:** Create `docs/shared/create-a-space.md`. Cover creating a Space to deploy into.
- **Done when:** The file exists and the link resolves.

### shared-configure-git-for-code-capsules
- **ID:** shared-configure-git-for-code-capsules
- **Type:** Shared page
- **Title:** Create the shared Git connection page.
- **Problem:** The card "🔌 GitHub connected" and the troubleshooting entry "The Git Repository dropdown is empty" both link to `/docs/shared/configure-git-for-code-capsules`. `docs/shared/` does not exist.
- **Rule:** `how_to_format.md`, Prerequisites. Check 2 and Check 3.
- **Change:** Create `docs/shared/configure-git-for-code-capsules.md`. Cover linking GitHub so the forked repo appears in the capsule wizard.
- **Done when:** The file exists and both links resolve.

## Proposed outline

Doc type: how-to. Template sections in order.

- **Title and description:** `import DocCardList from '@theme/DocCardList';`, then `# Host Your Next.js Application`, then the two-sentence description: "Deploy a server-rendered Next.js application on Code Capsules. When you finish, the first build is in progress on the **Deploy** tab **Builds** section."
- **## Prerequisites:** one `DocCardList` with four cards, unchanged: `👤 Code Capsules account`, `🍴 Fork demo-nextjs`, `📦 A Space`, `🔌 GitHub connected`. Targets are the four shared pages.
- **## Deploy your Next.js app:** one numbered list, unchanged titles: Open the capsule wizard, Choose capsule details, Choose a plan, Connect the repository, Set run command, Check the build (last step ends with the first build in progress).
- **## Troubleshooting:** two `<details>` entries. Second entry links to a `/docs/` path (next.js-2, next.js-3).
