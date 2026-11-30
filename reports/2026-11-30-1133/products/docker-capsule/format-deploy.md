# Format report: docs/products/docker-capsule/deploy.md

- **Run timestamp:** 2026-11-30-1133
- **Doc file:** `docs/products/docker-capsule/deploy.md`
- **Doc type:** How-to guide (decided in Step 1; `doc_type` is missing from frontmatter)
- **Template used:** `formats/how_to_format.md`
- **Feature and goal:** Deploy a Docker Capsule (GOAL: Expect to see the capsule wizard steps completed and the capsule created)
- **Format check:** fail

## Step 1: Doc type

The page has no `doc_type` in its frontmatter, so the type was decided from the page. It has a goal-shaped title and a prerequisites card list, which fits a How-to guide. It also has an `## Overview` and a `## Related` section, which are Explanation and Reference content, and it has no steps. The page mixes types, so Step 1 fails. Checks below run against the How-to template.

## Content list

Heading shown is the heading the item currently sits under.

1. "Choose Git or an existing image to deploy a Docker Capsule." (under `## Prerequisites`, after the cards). Label: `remove`. It is the description, placed after the cards instead of directly under the title.
2. Card: "👤 Code Capsules account. Sign up and open your Personal Team." (under `## Prerequisites`). Label: `prerequisite`.
3. Card: "📦 A Space. Create a Space to deploy into." (under `## Prerequisites`). Label: `prerequisite`.
4. Card: "🔌 GitHub connected. Link GitHub so repos appear in the wizard." (under `## Prerequisites`). Label: `prerequisite`.
5. "Docker Capsules deploy from a **Git repository** with a `Dockerfile` or from a **public container image**." (under `## Overview`). Label: `remove`. It explains a product concept.
6. Card: "🛠️ Deploy from Git. Build from a Dockerfile in your repo." (under `## Related`). Label: `remove`. It links to another guide.
7. Card: "🛠️ Deploy from image. Pull a public container image." (under `## Related`). Label: `remove`. It links to another guide.
8. Card: "💡 Docker overview. When to use Docker Capsules." (under `## Related`). Label: `remove`. It links to another page.
9. "Confirm you are signed in to the correct Team and Space, then run through the steps again from the start." (under `## Troubleshooting`, body of the entry "The UI does not match these steps"). Label: `prerequisite`. It is covered by cards 2 and 3. It also refers to steps that do not exist.

No instruction in this doc is labelled `goal`. No `## Steps` section exists.

## Check results

| Check | Applies to How-to | Status | Reason |
|---|---|---|---|
| Step 1: Doc type | yes | fail | `doc_type` missing. Page mixes Overview and Related content with a prerequisites list and no steps. |
| Check 1: Content (goal steps) | yes | fail | No `## Steps` section. Steps do not reach the goal, and the description does not say the capsule is created. |
| Check 2: Prerequisites | yes | fail | All three prerequisite links point to `/docs/shared/...` pages. `docs/shared/` does not exist, so none of the three pages exist. Each prerequisite is listed and linked. |
| Check 3: Links | yes | fail | Three internal links point to missing shared pages. `/products/docker-capsule/git/deploy`, `/products/docker-capsule/image/deploy`, and `/products/docker-capsule/index` exist. No images. |
| Check 4: Format and style | yes | fail | See checklist below. |

### Check 1 goal steps detail

- Any `goal` instruction outside `## Steps`: not applicable (no goal instructions).
- Any `prerequisite` or `remove` instruction inside `## Steps`: not applicable (no steps).
- Steps stop before the goal, or the last step does not show the goal: fail (no steps).
- `## Goal` does not match the feature's goal: fail. The description ("Choose Git or an existing image...") does not say the capsule is created.

### Check 4 checklist

Rules come from `how_to_format.md` and `writing_style.md`. Card emoji are not checked, per `FORMAT.MD`.

- **R1** (how_to, Title and description; writing_style, Every doc): frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`. Pass.
- **R2** (how_to, Title and description): `import DocCardList from '@theme/DocCardList';` directly after frontmatter. Pass.
- **R3** (how_to, Title and description): one `#` title. `# Deploy a Docker Capsule`. Pass.
- **R4** (how_to, Title and description): directly under the title, one or two sentences repeat the description and match the goal. Fail. Text: the description sentence sits after the prerequisite cards, and it does not say what the reader sees at the end.
- **R5** (how_to, Title and description): nothing between title and `## Prerequisites`. Pass.
- **R6** (how_to, Sections): sections must be Title, Prerequisites, `## <Verb> your <Thing>`, Troubleshooting, in that order, and no others. Fail. Text: `## Overview` and `## Related` are extra, and no `## <Verb> your <Thing>` heading exists.
- **R7** (how_to, Prerequisites): one `<DocCardList>`. Pass.
- **R8** (how_to, Prerequisites): card `type` is `'link'`. Pass.
- **R9** (how_to, Prerequisites): `href` is `/docs/shared/<page>`. Pass (existence is a Check 2 result).
- **R10** (how_to, Prerequisites): `label` is one emoji then two to four words. Pass ("Code Capsules account", "A Space", "GitHub connected").
- **R11** (how_to, Prerequisites): `description` is one line. Pass.
- **R12** (how_to, Prerequisites): do not explain prerequisites on the page. Pass.
- **R13** (how_to, Steps): heading must be `## <Verb> your <Thing>`. Fail. Text absent.
- **R14** (how_to, Steps): steps must be one numbered list directly under the heading. Fail. Text absent.
- **R15** (how_to, Steps; writing_style, Page pieces): each step has a bold title alone on its first line and a description. Fail. Text absent.
- **R16** (how_to, Steps): steps contain only actions needed to reach the goal. Pass (no steps).
- **R17** (how_to, Steps): each step is one action or one screen, with visible page names in bold. Pass (no steps).
- **R18** (how_to, Steps): steps must not contain images, tips, or admonitions. Pass.
- **R19** (how_to, Steps): the last step must end with the reader seeing the goal. Fail. Text absent.
- **R20** (how_to, Troubleshooting): at least one entry. Pass.
- **R21** (how_to, Troubleshooting): each entry is one `<details>` block. Pass.
- **R22** (how_to, Troubleshooting): `<summary>` is one line. Pass.
- **R23** (how_to, Troubleshooting): body is one or two sentences, cause then fix. Pass (one sentence).
- **R24** (how_to, Troubleshooting): blank line after `</summary>` and before `</details>`. Pass.
- **R25** (writing_style, Page pieces): troubleshooting uses plain `<details>` with no `style` prop. Pass.
- **R26** (writing_style, Every doc): pages that use cards import `DocCardList` between frontmatter and title. Pass.
- **R27** (writing_style, Every doc): shared prerequisite pages live in `docs/shared/`. Fail. Text: links point to `/docs/shared/create-an-account`, `/docs/shared/create-a-space`, `/docs/shared/configure-git-for-code-capsules`. The `docs/shared/` directory does not exist.
- **R28** (writing_style, Words): address the reader as "you" and write steps in the imperative. Pass.
- **R29** (writing_style, Words): no "simply", "just", or "easy". Pass (text absent).
- **R30** (writing_style, Words): UI labels in bold. Pass (no UI labels).
- **R31** (writing_style, Words): values the reader types in code format. Pass (none).
- **R32** (writing_style, Words): do not name UI frameworks. Pass.
- **R33** (writing_style, Page pieces): prerequisites, Next steps, and Related are `DocCardList` cards. Pass.
- **R34** (writing_style, Page pieces): card title is two to five words, and description is one line. Pass.
- **R35** (writing_style, Page pieces): troubleshooting entries use the plain `<details>` pattern. Pass (same as R25).
- **R36** (writing_style, Links and images): internal links use the docs path, such as `/docs/shared/create-an-account`. Fail. Text: `href: '/products/docker-capsule/git/deploy'`, `href: '/products/docker-capsule/image/deploy'`, `href: '/products/docker-capsule/index'` in `## Related`. (Section is removed by the fix, but the rule still applies to any link kept.)
- **R37** (writing_style, Links and images): link text says where the link goes, never "here". Pass.
- **R38** (writing_style, Links and images): no screenshots or images. Pass.

## Tickets

### deploy-1: Add doc type
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to the frontmatter.
- **Problem:** The frontmatter has `slug`, `title`, `description`, `sidebar_label`, and `doc_version`, but no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter: every doc must declare its type.
- **Change:** Add `doc_type: how-to` to the frontmatter block.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### deploy-2: Wrong doc type
- **Type:** Wrong doc type
- **Title:** Rewrite the page as a single How-to guide, and move the Overview and Related content out.
- **Problem:** The page has an `## Overview` (`Docker Capsules deploy from a **Git repository** with a Dockerfile or from a **public container image**.`) and a `## Related` card list, which are Explanation and Reference content. It has no steps, so it is not a How-to guide.
- **Rule:** `FORMAT.MD`, Step 1: a doc fails if it mixes types. `writing_style.md`, Choose the doc type: one page is one type.
- **Change:** Keep this page as one How-to guide for deploying a Docker Capsule. Move the Overview sentence to `docs/products/docker-capsule/index.md`, which is the "Docker overview" page the Related card already links to. Drop the Related cards, since How-to guides do not have a Related section. Git and image deployment are separate tasks, so this page covers one path only. Choose the path and state it in the steps.
- **Done when:** The page has one type, the frontmatter matches it, and no Overview or Related section remains on the page.

### deploy-3: Missing goal step
- **Type:** Missing goal step
- **Title:** Write the wizard steps that create the capsule.
- **Problem:** The page has no `## <Verb> your <Thing>` section and no numbered steps. Its only instruction in the body is "Confirm you are signed in ... then run through the steps again from the start," which refers to steps that do not exist.
- **Rule:** `how_to_format.md`, Steps: the steps must be one numbered list, and the last step must end with the reader seeing the goal. `FORMAT.MD`, Check 1: steps must reach the goal.
- **Change:** Add `## Deploy your Docker Capsule` with numbered steps from the start of the capsule wizard to the capsule being created. Each step gets a bold title and a short description. The last step says the reader sees the capsule created. Start the steps from a reader who has the three prerequisites. Do not repeat the prerequisites as steps.
- **Done when:** The steps cover the wizard from start to the capsule being created, and the last step says the reader sees the capsule created.

### deploy-4: Format fix
- **Type:** Format fix
- **Title:** Bring the page to the How-to template.
- **Problem:** The description sits after the prerequisite cards instead of under the title, the section headings do not match the template, and one Related link does not use the `/docs/` path.
- **Rule:** `how_to_format.md`, Title and description and Sections. `writing_style.md`, Links and images.
- **Change:**
  - [ ] Move "Choose Git or an existing image to deploy a Docker Capsule." out of `## Prerequisites`. Rewrite it as one or two sentences directly under `# Deploy a Docker Capsule`, saying the reader sees the capsule created. This is R4.
  - [ ] Remove `## Overview` and its sentence. See deploy-2. This is R6.
  - [ ] Remove `## Related` and its three cards. This is R6 and R36.
  - [ ] Add the `## <Verb> your <Thing>` heading for the steps. See deploy-3. This is R13.
  - [ ] Keep `## Prerequisites` and its three cards as they are. They pass R7 to R12.
  - [ ] Keep `## Troubleshooting` as it is. It passes R20 to R25.
- **Done when:** Re-running the format check on this page shows R4, R6, R13, R36 as pass, and the headings are Title, Prerequisites, `## Deploy your Docker Capsule`, Troubleshooting, in that order.

### shared-create-an-account
- **Type:** Shared page
- **Title:** Create the shared page for the Code Capsules account prerequisite.
- **Problem:** `docs/products/docker-capsule/deploy.md` links to `/docs/shared/create-an-account`, which does not exist. `docs/shared/` does not exist.
- **Rule:** `writing_style.md`, Every doc: shared prerequisite pages live in `docs/shared/`. `FORMAT.MD`, Check 2 and Check 3.
- **Change:** Create `docs/shared/create-an-account.md`. Cover: sign up for a Code Capsules account, and open your Personal Team. Use the card text as the outline: "Sign up and open your Personal Team."
- **Done when:** `docs/shared/create-an-account.md` exists and the link from the prerequisites card resolves.

### shared-create-a-space
- **Type:** Shared page
- **Title:** Create the shared page for creating a Space.
- **Problem:** The page links to `/docs/shared/create-a-space`, which does not exist.
- **Rule:** `writing_style.md`, Every doc: shared prerequisite pages live in `docs/shared/`. `FORMAT.MD`, Check 2 and Check 3.
- **Change:** Create `docs/shared/create-a-space.md`. Cover: create a Space to deploy into. Use the card text as the outline.
- **Done when:** `docs/shared/create-a-space.md` exists and the link from the prerequisites card resolves.

### shared-configure-git-for-code-capsules
- **Type:** Shared page
- **Title:** Create the shared page for connecting GitHub.
- **Problem:** The page links to `/docs/shared/configure-git-for-code-capsules`, which does not exist.
- **Rule:** `writing_style.md`, Every doc: shared prerequisite pages live in `docs/shared/`. `FORMAT.MD`, Check 2 and Check 3.
- **Change:** Create `docs/shared/configure-git-for-code-capsules.md`. Cover: link GitHub so repos appear in the wizard. Use the card text as the outline.
- **Done when:** `docs/shared/configure-git-for-code-capsules.md` exists and the link from the prerequisites card resolves.

## Proposed outline

This is the page as a How-to outline. It is not the full doc.

- Frontmatter: `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, `doc_type: how-to`
- `import DocCardList from '@theme/DocCardList';`
- `# Deploy a Docker Capsule`
- One or two sentences under the title: what the reader sees at the end (the capsule created).
- `## Prerequisites`: three cards, unchanged (`/docs/shared/create-an-account`, `/docs/shared/create-a-space`, `/docs/shared/configure-git-for-code-capsules`).
- `## Deploy your Docker Capsule`: one numbered list, from the start of the wizard to the capsule created. Last step: the reader sees the capsule created.
- `## Troubleshooting`: the existing "The UI does not match these steps" entry, unchanged.

## Notes on this run

- `DOCUMENTED_FEATURES.md` was not read. The goal came from the run instructions.
- `reports/` folders were not read. Existing shared-page tickets from earlier runs were not checked, so the three shared-page tickets may duplicate ones already raised.
- Open pull requests were not checked for the same reason.
