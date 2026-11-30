# Format check: docs/frontend/angular.md

- **Run timestamp:** 2026-11-30-1133
- **Doc file:** docs/frontend/angular.md
- **Doc type:** how-to (frontmatter has no `doc_type`, so the type was decided from the page; see Add doc type)
- **Template used:** formats/how_to_format.md (checklist rules also from formats/writing_style.md)
- **Feature and goal:** Host an Angular Application. GOAL: Expect to see the first build in progress on the Deploy tab Builds section.
- **Format check:** fail
- **Not checked:** reports/ folders and open pull requests were not read (run limits). An existing ticket for any shared page below may already exist; if so, reference it instead of creating a new one.

## Content list

Under `# Host Your Angular Application` (no `##` heading):
1. Intro sentence, "Deploy an Angular application on Code Capsules. When you finish, the first build is in progress on the **Deploy** tab **Builds** section." (description, not an instruction)

Under `## Prerequisites`:
2. 👤 Code Capsules account: `prerequisite`
3. 🍴 Fork demo-angular: `prerequisite`
4. 📦 A Space: `prerequisite`
5. 🔌 GitHub connected: `prerequisite`

Under `## Deploy your Angular app`:
6. Open the capsule wizard (open the Space, click **+**, select **New Capsule**): `goal`
7. Choose capsule details (Frontend Capsule, Team, Space, Next): `goal`
8. Choose static hosting (**Static**, Next): `goal`
9. Choose a plan (**Free**, Next): `goal`
10. Connect the repository (`codecapsules-io/demo-angular`, branch `main`): `goal`
11. Set build settings (`npm run build`, `dist/ng4-complete-guide`, Build & Deploy): `goal`
12. Check the build (capsule **Deploy** tab, **Builds**; "The first build is in progress or queued."): `goal`

Under `## Troubleshooting`:
13. "The Git Repository dropdown is empty": troubleshooting entry (required section)
14. "The build fails because dist/ng4-complete-guide is missing": troubleshooting entry (required section)

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content (goal steps) | yes | pass | Items 6 to 12 are `goal` and sit under `## Deploy your Angular app`. Items 2 to 5 are `prerequisite` and sit under `## Prerequisites`. No `prerequisite` or `remove` item is inside Steps. Item 12 says what the reader sees. The description matches the goal. |
| Check 2: Prerequisites | yes | pass | All four prerequisites are in `## Prerequisites` as one `DocCardList`, each with a `/docs/shared/` link. None is explained on the page. The four shared pages do not exist yet; see the Shared page tickets. |
| Check 3: Links | yes | fail | `/docs/shared/create-an-account`, `/docs/shared/fork-a-demo-repo`, `/docs/shared/create-a-space`, and `/docs/shared/configure-git-for-code-capsules` (card links, plus the troubleshooting link) point to `docs/shared/`, which does not exist. No images. No live-site links. |
| Check 4: Format and style | yes | pass | Every rule below passes. |
| Step 1: Doc type | yes | fail | `doc_type` missing from frontmatter. Raised as Add doc type. |

### Check 4 checklist

Rules are numbered in the order of formats/how_to_format.md (R1 to R27), then formats/writing_style.md (R28 to R46).

- R1 (how_to_format.md, Built-in pieces, line 7): only Markdown, `DocCardList`, and `<details>`; no custom components, CSS, inline `style`, or other files. Doc uses `DocCardList` and `<details>` only, no `style` props: pass.
- R2 (how_to_format.md, Sections, line 37): sections are Title and description, `## Prerequisites`, `## <Verb> your <Thing>`, `## Troubleshooting`, in that order, and no others. Doc headings match in order: pass.
- R3 (how_to_format.md, Title and description, line 41): frontmatter, DocCardList import, one `#` title, one or two sentences on the end result. Import at line 11, title at line 13, two sentences at line 15: pass.
- R4 (how_to_format.md, line 46): no Goal, Screenshots, Setup, Next steps, or Video sections. Text absent: pass.
- R5 (how_to_format.md, line 65): `import DocCardList from '@theme/DocCardList';`. Line 11: pass.
- R6 (how_to_format.md, line 66): one `#` title. Line 13: pass.
- R7 (how_to_format.md, line 67): under the title, one or two sentences repeat the description and match the goal. Line 15 repeats the frontmatter description: pass.
- R8 (how_to_format.md, line 68): nothing between title and `## Prerequisites` except the repeated sentences. Pass.
- R9 (how_to_format.md, line 73): prerequisites are one `<DocCardList>` with one item each. Pass.
- R10 (how_to_format.md, line 74): `type: 'link'` on every item. Pass.
- R11 (how_to_format.md, line 75): `href` is `/docs/shared/<page>`, never the live product site. Pass.
- R12 (how_to_format.md, line 76): `label` is one emoji then two to four words. Labels have 2 to 3 words. Pass.
- R13 (how_to_format.md, line 77): `description` is one line. Pass.
- R14 (how_to_format.md, line 79): prerequisites are not explained on the page. Pass.
- R15 (how_to_format.md, line 84): step heading is `## <Verb> your <Thing>`. `## Deploy your Angular app`: pass.
- R16 (how_to_format.md, line 85): steps are one numbered list directly under the heading. Pass.
- R17 (how_to_format.md, line 86): each step has a bold imperative title on its first line and no "Step N:". Pass.
- R18 (how_to_format.md, line 87): each description is one to three short sentences, or a short bulleted list for several values. Each step has one or two sentences. Pass.
- R19 (how_to_format.md, line 88): steps contain only actions needed for the goal. Pass.
- R20 (how_to_format.md, line 89): each step is one action or one screen, with the visible screen name in bold. Steps 2 to 7 bold their screen names. Step 1 names no screen in bold; doubtful, so pass. Pass.
- R21 (how_to_format.md, line 90): no images, tips, or admonitions in steps. Pass.
- R22 (how_to_format.md, line 91): last step ends with the reader seeing the goal. Step 12: "The first build is in progress or queued." Pass.
- R23 (how_to_format.md, line 95): at least one troubleshooting entry. Two entries. Pass.
- R24 (how_to_format.md, line 96): each entry is one `<details>` block. Pass.
- R25 (how_to_format.md, line 97): one-line `<summary>` with the symptom as the reader sees it. Pass.
- R26 (how_to_format.md, line 98): body is one or two sentences, cause then fix. Both bodies have two sentences. Pass.
- R27 (how_to_format.md, line 99): blank line after `</summary>` and before `</details>`. Pass.
- R28 (how_to_format.md, template frontmatter): `slug`, `title`, `description`, `sidebar_label`, `doc_version` present and non-empty. Pass.
- R29 (writing_style.md, line 13): frontmatter has `slug`, `title`, `description`, `sidebar_label`, and `doc_version: drift`. Pass.
- R30 (writing_style.md, line 14): one `#` title with the description repeated under it. Same as R6 and R7: pass.
- R31 (writing_style.md, line 15): pages with cards import `DocCardList` between frontmatter and title. Pass.
- R32 (writing_style.md, line 16): shared prerequisite pages live in `docs/shared/`, are linked, and their steps are not repeated. Links target `docs/shared/`; no steps repeated. Existence is in Check 3: pass.
- R33 (writing_style.md, line 19): address the reader as "you" and write steps in the imperative. Pass.
- R34 (writing_style.md, line 20): no "simply", "just", or "easy". Text absent: pass.
- R35 (writing_style.md, line 21): UI labels in bold. Pass.
- R36 (writing_style.md, line 22): typed values in code format. `npm run build`, `dist/ng4-complete-guide`, `main`, and the repository are in code. On-screen option names are bold as UI labels. Pass.
- R37 (writing_style.md, line 23): controls named by what they say or do, not by colour or position alone. Step 1 uses "yellow **+**" with the symbol; doubtful, so pass.
- R38 (writing_style.md, line 24): no UI framework names. "Angular" is the app framework named by the goal, not a UI widget library. Pass.
- R39 (writing_style.md, line 29): cards are `{type, href, label, description}` in a `DocCardList`, with 2 to 5 word titles and one-line descriptions. Pass. (Card emoji not checked, per FORMAT.MD.)
- R40 (writing_style.md, line 45): every card has a link. Pass.
- R41 (writing_style.md, line 46): steps are bold title alone on its line, blank line, then description. Pass.
- R42 (writing_style.md, line 53): troubleshooting is a plain collapsed `<details>` with no `style` prop. Pass.
- R43 (writing_style.md, line 65): internal links use the docs path. Pass.
- R44 (writing_style.md, line 66): link text says where the link goes, never "here". Link text is "Configure Git for Code Capsules". Pass.
- R45 (writing_style.md, line 67): no screenshots or images. Pass.
- R46 (writing_style.md, line 10 and how_to_format.md, line 3): one page is one type. Only How-to content. Pass.

## Tickets

### angular-1
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to the frontmatter
- **Problem:** The frontmatter of docs/frontend/angular.md has `slug`, `description`, `title`, `sidebar_label`, and `doc_version`, but no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter: every doc declares its type.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### shared-create-an-account
- **Type:** Shared page
- **Title:** Create the shared account page
- **Problem:** The first prerequisite card, "👤 Code Capsules account", links to `/docs/shared/create-an-account`. `docs/shared/` does not exist.
- **Rule:** how_to_format.md, Prerequisites: each prerequisite links to a shared page in `docs/shared/`. FORMAT.MD, Check 3: links must point to existing pages.
- **Change:** Create `docs/shared/create-an-account.md` with slug `/shared/create-an-account`. Outline: how to sign up for Code Capsules and open the Personal Team. The guide's card description is the only source for this content: "Sign up and open your Personal Team."
- **Done when:** `docs/shared/create-an-account.md` exists with slug `/shared/create-an-account`, and the card link resolves.

### shared-fork-a-demo-repo
- **Type:** Shared page
- **Title:** Create the shared fork-a-demo-repo page
- **Problem:** The "🍴 Fork demo-angular" card links to `/docs/shared/fork-a-demo-repo`. The page does not exist.
- **Rule:** how_to_format.md, Prerequisites, and FORMAT.MD, Check 3.
- **Change:** Create `docs/shared/fork-a-demo-repo.md` with slug `/shared/fork-a-demo-repo`. Outline: fork `codecapsules-io/demo-angular` on GitHub. Source: the card description "Fork codecapsules-io/demo-angular on GitHub."
- **Done when:** `docs/shared/fork-a-demo-repo.md` exists with slug `/shared/fork-a-demo-repo`, and the card link resolves.

### shared-create-a-space
- **Type:** Shared page
- **Title:** Create the shared create-a-space page
- **Problem:** The "📦 A Space" card links to `/docs/shared/create-a-space`. The page does not exist.
- **Rule:** how_to_format.md, Prerequisites, and FORMAT.MD, Check 3.
- **Change:** Create `docs/shared/create-a-space.md` with slug `/shared/create-a-space`. Outline: create a Space to deploy into. Source: the card description "Create a Space to deploy into."
- **Done when:** `docs/shared/create-a-space.md` exists with slug `/shared/create-a-space`, and the card link resolves.

### shared-configure-git-for-code-capsules
- **Type:** Shared page
- **Title:** Create the shared configure-git-for-code-capsules page
- **Problem:** The "🔌 GitHub connected" card links to `/docs/shared/configure-git-for-code-capsules`, and the first troubleshooting entry links to the same page. The page does not exist.
- **Rule:** how_to_format.md, Prerequisites, and FORMAT.MD, Check 3.
- **Change:** Create `docs/shared/configure-git-for-code-capsules.md` with slug `/shared/configure-git-for-code-capsules`. Outline: link GitHub to Code Capsules so the fork appears in the capsule wizard, and confirm `codecapsules-io/demo-angular` is listed in the granted repositories. Source: the card description "Link GitHub so the fork appears in the wizard," and the troubleshooting entry.
- **Done when:** `docs/shared/configure-git-for-code-capsules.md` exists with slug `/shared/configure-git-for-code-capsules`, and both the card link and the troubleshooting link resolve.

## Proposed outline

```
# Host Your Angular Application
  description: Deploy an Angular application on Code Capsules. ... first build in progress on Deploy > Builds.
  (repeat description under the title)

## Prerequisites
  DocCardList, one card each:
  - 👤 Code Capsules account -> /docs/shared/create-an-account
  - 🍴 Fork demo-angular -> /docs/shared/fork-a-demo-repo
  - 📦 A Space -> /docs/shared/create-a-space
  - 🔌 GitHub connected -> /docs/shared/configure-git-for-code-capsules

## Deploy your Angular app
  1. **Open the capsule wizard**
  2. **Choose capsule details**
  3. **Choose static hosting**
  4. **Choose a plan**
  5. **Connect the repository**
  6. **Set build settings**
  7. **Check the build** (ends with the first build in progress or queued)

## Troubleshooting
  - <details> The Git Repository dropdown is empty
  - <details> The build fails because dist/ng4-complete-guide is missing
```

The outline keeps the doc's existing structure. The fixes are the frontmatter key (angular-1) and the four shared pages. Once those pages exist, the doc should pass Check 2 and Check 3 as written.
