# Format check: docs/products/docker-capsule/logs.md

- Run timestamp: 2026-11-30-1133
- Doc file: docs/products/docker-capsule/logs.md
- Doc type: how-to (frontmatter has no `doc_type`, so the type was decided from the page)
- Template used: formats/how_to_format.md
- Feature and goal: View Logs for a Docker Container. GOAL: Expect to see build, runtime, and access logs.
- Format check: fail

Scope notes: the goal was taken from the run brief. DOCUMENTED_FEATURES.md was not read, because the run limits allowed only this doc and formats/. The reports/ folder was not read, so existing Shared page tickets were not cross-checked. Link targets were checked by file path with `test -e`, not by slug.

## Content list

1. `goal`, under the title: "View build, runtime, and access logs for your Docker Capsule."
2. `prerequisite`, under `## Prerequisites`: 👤 Code Capsules account, linked to `/docs/shared/create-an-account`.
3. `prerequisite`, under `## Prerequisites`: 📦 A Space, linked to `/docs/shared/create-a-space`.
4. `prerequisite`, under `## Prerequisites`: 🛠️ Docker Capsule, linked to `/products/docker-capsule/git/deploy`.
5. `goal`, under `## View logs`, step 1: "Open the Space and select the Docker Capsule."
6. `goal`, under `## View logs`, step 2: "Click the **Logs** tab."
7. `goal`, under `## View logs`, step 3: "Open **Capsule logs**, **Build logs**, or **Access logs** as listed. Scroll to the latest entries after a deploy."
8. Under `## Troubleshooting`, entry "Build logs are empty": "Trigger a new build from the **Deploy** tab or push to the connected branch, then refresh **Build logs**." Troubleshooting is not labelled in Check 1.

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content | yes | fail | The last step (step 3, under `## View logs`) does not say the reader sees build, runtime, and access log entries. |
| Check 2: Prerequisites | yes | fail | The Docker Capsule prerequisite links to `/products/docker-capsule/git/deploy`, not a page in `docs/shared/`. Both shared pages it links to are missing. |
| Check 3: Links | yes | fail | `/docs/shared/create-an-account` and `/docs/shared/create-a-space` do not exist (`docs/shared/` is absent). The Docker Capsule href has no `/docs/` prefix. |
| Check 4: Format and style | yes | fail | Rules R7, R8, R12, R17, R24, R30, R32, and R45 fail (see checklist). |

## Check 4 checklist

Rules are taken from how_to_format.md and writing_style.md.

- R1 (how_to_format.md, Built-in pieces): no custom components, CSS, inline style props, or other files. pass. No `style` props in the doc.
- R2 (how_to_format.md, Sections): order is title, `## Prerequisites`, `## <Verb> your <Thing>`, `## Troubleshooting`, with no extra sections. pass.
- R3 (how_to_format.md, Sections): no Goal, Screenshots, Setup, Next steps, or Video sections. pass.
- R4 (how_to_format.md, Title and description): frontmatter, DocCardList import, one `#` title, and one or two sentences. pass.
- R5 (how_to_format.md, Title and description): DocCardList imported directly after frontmatter. pass. Line 10.
- R6 (how_to_format.md, Title and description): one `#` title. pass. Line 12.
- R7 (how_to_format.md, Title and description): the sentence directly under the title repeats the description and matches the goal. fail. Line 14 reads "View build, runtime, and access logs for your Docker Capsule." Line 5 reads "View logs from your Docker Capsule on Code Capsules to monitor container output and access requests and debug issues with your running application." The sentences differ.
- R8 (how_to_format.md, Title and description; template `# <Title>` with frontmatter `title`): the `#` title matches the frontmatter title. fail. Line 12 reads "# Logs logs". Line 3 reads "How to View Logs for a Docker Container".
- R9 (how_to_format.md, Title and description): nothing between the title and `## Prerequisites` except the intro sentence. pass.
- R10 (how_to_format.md, Prerequisites): one `DocCardList` with one item per prerequisite. pass.
- R11 (how_to_format.md, Prerequisites): every item has `type: 'link'`. pass.
- R12 (how_to_format.md, Prerequisites): every `href` is a shared page `/docs/shared/<page>`. fail. Line 22 reads `href: '/products/docker-capsule/git/deploy'`.
- R13 (how_to_format.md, Prerequisites): label is one emoji, then two to four words. pass.
- R14 (how_to_format.md, Prerequisites): description is one line. pass.
- R15 (how_to_format.md, Prerequisites; writing_style.md, emoji table): emojis come from the table. pass. 👤, 📦, and 🛠️ are all in the table.
- R16 (how_to_format.md, Prerequisites): no prerequisite is explained on the page. pass.
- R17 (how_to_format.md, Steps): heading is `## <Verb> your <Thing>`. fail. Line 27 reads "## View logs".
- R18 (how_to_format.md, Steps): steps form one numbered list directly under the heading. pass.
- R19 (how_to_format.md, Steps; writing_style.md, Page pieces): each step has a bold title alone on its first line, and no "Step N:". pass. Lines 29, 33, 37.
- R20 (how_to_format.md, Steps): each description is one to three short sentences. pass.
- R21 (how_to_format.md, Steps): steps contain only actions needed for the goal. pass.
- R22 (how_to_format.md, Steps): each step is one action or one screen, and a named screen is in bold. pass.
- R23 (how_to_format.md, Steps): steps contain no images, tips, or admonitions. pass.
- R24 (how_to_format.md, Steps): the last step ends with the reader seeing the goal. fail. Line 39 reads "Scroll to the latest entries after a deploy." It does not say the reader sees build, runtime, and access log entries.
- R25 (how_to_format.md, Troubleshooting): at least one entry. pass. Line 43.
- R26 (how_to_format.md, Troubleshooting): each entry is one `<details>` block with a one-line `<summary>`. pass.
- R27 (how_to_format.md, Troubleshooting): body is one or two sentences. pass. Line 46 is one sentence.
- R28 (how_to_format.md, Troubleshooting): blank line after `</summary>` and before `</details>`. pass.
- R29 (writing_style.md, Every doc): frontmatter has `slug`, `title`, `description`, `sidebar_label`, and `doc_version: drift`. pass. Lines 2 to 7.
- R30 (writing_style.md, Every doc): one `#` title, with one or two sentences repeating the description. fail. Same text as R7.
- R31 (writing_style.md, Every doc): pages with cards import DocCardList between frontmatter and title. pass.
- R32 (writing_style.md, Every doc): shared prerequisite pages live in `docs/shared/` and are linked, not repeated. fail. Same text as R12.
- R33 (writing_style.md, Words): address the reader as "you" and write steps in the imperative. pass.
- R34 (writing_style.md, Words): no "simply", "just", or "easy". pass. None present.
- R35 (writing_style.md, Words): UI labels in bold. pass. **Logs**, **Capsule logs**, **Build logs**, **Access logs**, **Deploy**.
- R36 (writing_style.md, Words): values the reader types or selects are in code format. pass. None are typed.
- R37 (writing_style.md, Words): controls are named by what they say or do. pass.
- R38 (writing_style.md, Words): no UI framework names. pass.
- R39 (writing_style.md, Page pieces): prerequisites are cards in a DocCardList, not bullets. pass.
- R40 (writing_style.md, Page pieces): card titles are two to five words, and card descriptions are one line. pass.
- R41 (writing_style.md, Page pieces): card emoji comes from the table. pass. Same as R15.
- R42 (writing_style.md, Page pieces): every card has a link. pass.
- R43 (writing_style.md, Page pieces): steps are a numbered list with a bold title first. pass. Same as R19.
- R44 (writing_style.md, Page pieces): troubleshooting entries are plain `<details>` blocks with no `style` prop. pass.
- R45 (writing_style.md, Links and images): internal links use the docs path, such as `/docs/shared/...`. fail. Line 22 reads `/products/docker-capsule/git/deploy`, which has no `/docs/` prefix.
- R46 (writing_style.md, Links and images): link text says where the link goes. pass.
- R47 (writing_style.md, Links and images): no screenshots or images. pass.

## Tickets

### logs-1: Add doc type
- **ID:** logs-1
- **Type:** Add doc type
- **Title:** Add doc_type to the frontmatter.
- **Problem:** The frontmatter (lines 1 to 8) has no `doc_type`.
- **Rule:** FORMAT.MD, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### logs-2: Format fix
- **ID:** logs-2
- **Type:** Format fix
- **Title:** Bring the page to the how-to template.
- **Problem:** Checks R7, R8, R12, R17, R30, R32, and R45 fail, as listed in the checklist above.
- **Rule:** how_to_format.md, Title and description; Prerequisites; Steps. writing_style.md, Every doc; Links and images.
- **Change:**
  - [ ] Line 12: change `# Logs logs` to `# How to View Logs for a Docker Container`, matching the frontmatter title.
  - [ ] Line 14: make the sentence under the title repeat the description. Use one sentence that says the reader sees build, runtime, and access logs. The description (line 5) and the intro should say the same thing.
  - [ ] Line 27: change `## View logs` to `## View your Docker Capsule logs`.
  - [ ] Line 22: change the Docker Capsule prerequisite href to a shared page in `/docs/shared/`. See ticket shared-create-a-docker-capsule.
  - [ ] Lines 20 and 21: keep the hrefs as `/docs/shared/create-an-account` and `/docs/shared/create-a-space`, which are correct. Their pages are in tickets shared-create-an-account and shared-create-a-space.
- **Done when:** The checklist items above are done, and R7, R8, R12, R17, R30, R32, and R45 pass on a re-run.

### logs-3: Missing goal step
- **ID:** logs-3
- **Type:** Missing goal step
- **Title:** Make the last step show the build, runtime, and access logs.
- **Problem:** Step 3 under `## View logs` reads "Open **Capsule logs**, **Build logs**, or **Access logs** as listed. Scroll to the latest entries after a deploy." It does not say the reader sees the logs. The goal says "runtime logs," but the step says "Capsule logs."
- **Rule:** how_to_format.md, Steps: "The last step must end with the reader seeing the goal."
- **Change:** Rewrite step 3 so it ends with the reader seeing build, runtime, and access log entries. Use the same stream names as the goal, or state which stream is the runtime stream.
- **Done when:** The last step names build, runtime, and access log entries as what the reader sees, and the runtime stream name matches the goal.

### shared-create-an-account
- **ID:** shared-create-an-account
- **Type:** Shared page
- **Title:** Create the shared account page.
- **Problem:** Line 20 links to `/docs/shared/create-an-account`. `docs/shared/` does not exist.
- **Rule:** how_to_format.md, Prerequisites: a shared page must exist.
- **Change:** Create `docs/shared/create-an-account.md`. Outline: sign up for a Code Capsules account, and open your Personal Team.
- **Done when:** The file exists and the link on line 20 resolves.

### shared-create-a-space
- **ID:** shared-create-a-space
- **Type:** Shared page
- **Title:** Create the shared Space page.
- **Problem:** Line 21 links to `/docs/shared/create-a-space`. `docs/shared/` does not exist.
- **Rule:** how_to_format.md, Prerequisites: a shared page must exist.
- **Change:** Create `docs/shared/create-a-space.md`. Outline: create a Space to deploy into.
- **Done when:** The file exists and the link on line 21 resolves.

### shared-create-a-docker-capsule
- **ID:** shared-create-a-docker-capsule
- **Type:** Shared page
- **Title:** Create the shared Docker Capsule page.
- **Problem:** Line 22 links to `/products/docker-capsule/git/deploy`, a How-to guide outside `docs/shared/`. No shared page covers creating a Docker Capsule.
- **Rule:** how_to_format.md, Prerequisites: prerequisites link to a page in `docs/shared/`.
- **Change:** Create `docs/shared/create-a-docker-capsule.md`. Outline: create a Docker Capsule in a Space. The content should come from `docs/products/docker-capsule/git/deploy.md`, which was not read in this run, so the author should confirm the outline against that guide.
- **Done when:** The file exists, and line 22 links to `/docs/shared/create-a-docker-capsule`.

## Proposed outline

- Title (H1): How to View Logs for a Docker Container
- Intro sentence: View build, runtime, and access logs for your Docker Capsule.
- `## Prerequisites`: DocCardList with 👤 Code Capsules account, 📦 A Space, and 🛠️ Docker Capsule, each linked to a `/docs/shared/` page.
- `## View your Docker Capsule logs`
  1. **Open the Capsule**: open the Space and select the Docker Capsule.
  2. **Open Logs**: click the **Logs** tab.
  3. **Read the log streams**: open **Build logs**, **Capsule logs** (runtime), or **Access logs**, and see the build, runtime, and access log entries.
- `## Troubleshooting`
  - <details> "Build logs are empty": trigger a new build, then refresh **Build logs**.
