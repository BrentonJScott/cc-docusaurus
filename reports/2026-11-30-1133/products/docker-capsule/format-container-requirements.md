# Format report: container-requirements

## Header

- **Run timestamp:** 2026-11-30-1133
- **Doc file:** `docs/products/docker-capsule/container-requirements.md`
- **Doc type:** how-to (no `doc_type` in frontmatter; decided from structure: one task, numbered steps, prerequisite cards, troubleshooting)
- **Template used:** `formats/how_to_format.md`, with `formats/writing_style.md`
- **Feature and goal:** Docker Container Runtime Requirements (GOAL: Expect a container that meets the listed requirements to deploy and run)
- **Format check:** fail

## Content list (Check 1)

Labels: goal, prerequisite, remove. Troubleshooting and the title section are template sections, not steps.

1. "Every Docker Capsule must meet these runtime requirements whether built from Git or deployed from an image." Under: title (before `## Prerequisites`). Label: description (title section).
2. Card "🛠️ Deploy from Git". Under: `## Prerequisites`. Label: prerequisite.
3. Card "🛠️ Deploy from image". Under: `## Prerequisites`. Label: prerequisite.
4. Step 1 "Listen on the network port". Under: `## Meet your container requirements`. Label: goal.
5. Step 2 "Bind to all interfaces". Under: `## Meet your container requirements`. Label: goal.
6. Step 3 "Start on launch". Under: `## Meet your container requirements`. Label: goal.
7. Step 4 "Read PORT". Under: `## Meet your container requirements`. Label: goal.
8. Step 5 "Optional storage". Under: `## Meet your container requirements`. Label: remove (storage is optional and not needed for the goal). Its sentence "Published images that ignore `PORT` ... need the capsule **Network port** set to match the image" is a goal requirement inside a remove step.
9. Troubleshooting entry "The capsule URL does not respond". Under: `## Troubleshooting`. Template section, not a goal step.

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content (How-to goal steps) | yes | fail | Steps list requirements only and never tell the reader to deploy or run. The last step (item 8, line 45) does not say what the reader sees. Step 5 is labelled remove but sits inside `## Meet your container requirements`. |
| Check 2: Prerequisites | yes | fail | Both prerequisite cards link to `/products/docker-capsule/...` pages, not to `/docs/shared/<page>`. `docs/shared/` does not exist. |
| Check 3: Links | yes | fail | `/products/storage-capsule/deploy/` (line 45) points to a page that is not in `docs/`. The other internal targets exist: `git/deploy.md`, `image/deploy.md`, `configure.md` (the `#network-port` anchor was not verified), `logs.md`. |
| Check 4: Format and style | yes | fail | Rules R6, R11, R23, R30, R38 and R39 fail (see checklist). |
| Check 5 (doc vs code) | no | not applicable | Only run after Check 1 to 4 pass. |

## Check 4 checklist

Rules are numbered in template order. Each line gives pass or fail and the decisive text.

**how_to_format.md**

- R1: Sections are exactly title and description, `## Prerequisites`, `## Meet your container requirements`, `## Troubleshooting`, in that order, with no others. **pass**
- R2: Built-in pieces only (DocCardList, `<details>`); no custom components, CSS, `style` props, or other files. **pass**
- R3: Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`. **pass**
- R4: `import DocCardList from '@theme/DocCardList';` directly after the frontmatter (line 10). **pass**
- R5: One `#` title (line 12). **pass**
- R6: One or two sentences directly under the title repeat the description. **fail**. Line 14 reads "Every Docker Capsule must meet these runtime requirements whether built from Git or deployed from an image." It does not repeat the description on line 5 ("Make sure your container runs on a Code Capsules Docker Capsule: listen on the network port, bind to 0.0.0.0, start your app, and read the PORT variable.").
- R7: The description says what the reader has at the end and does not contradict the goal. **pass**
- R8: Nothing between the title and `## Prerequisites` except the sentence in R6 (no images, tips, or admonitions). **pass**
- R9: Prerequisites are one `<DocCardList>` with one item per prerequisite (lines 18-23). **pass**
- R10: Each item has `type: 'link'`. **pass**
- R11: Each href is a shared page `/docs/shared/<page>`. **fail**. Line 20 `href: '/products/docker-capsule/git/deploy'` and line 21 `href: '/products/docker-capsule/image/deploy'`.
- R12: Label is one emoji then 2 to 4 words. **pass**. "🛠️ Deploy from Git" and "🛠️ Deploy from image" (three words each).
- R13: Each description is one line. **pass**
- R14: Emoji is from the writing_style table. **pass**. 🛠️ is in the table.
- R15: Prerequisites are not explained on the page. **pass**
- R16: Steps heading matches `## <Verb> your <Thing>`. **pass**. "## Meet your container requirements" (line 25).
- R17: Steps are one numbered list directly under the heading. **pass**
- R18: Each step has a bold title alone on its first line and no "Step N:". **pass**
- R19: Each step description is one to three sentences. **pass**. Step 4 has two sentences. Step 5 has three.
- R20: Each step is one action or one screen. **pass**. Not settled by a test, so not a finding.
- R21: A page or screen with a visible name is in bold. **pass**. **Config** (line 41) and **Network port** (line 45).
- R22: Steps contain no images, tips, or admonitions. **pass**
- R23: The last step ends with the reader seeing the goal. **fail**. Line 45: "...need the capsule **Network port** set to match the image." No visible result is stated.
- R24: Troubleshooting has at least one entry (line 49). **pass**
- R25: Each entry is a `<details>` block. **pass**
- R26: Each `<summary>` is one line (line 50). **pass**
- R27: Each body is one or two sentences, cause then fix (lines 52). **pass**
- R28: Blank lines after `</summary>` and before `</details>` (lines 51, 53). **pass**

**writing_style.md**

- R29: One page is one type. **pass**
- R30: Address the reader as "you" and write steps in the imperative. **fail**. Step 1 (line 29) "Your application must listen on...", step 3 (line 37) "The image must define `CMD` or `ENTRYPOINT` that starts your application when the capsule runs.", and step 5 (line 45) "Files inside the container are ephemeral." are declarative, not imperative.
- R31: Short sentences, plain words; no "simply", "just", or "easy". **pass**. Searched; none found.
- R32: UI labels in bold, exactly as on screen. **pass**. **Config** and **Network port** (line 45). Line 29 names the same setting unbolded, but it describes a requirement and does not name an on-screen step; not a finding.
- R33: Values the reader types or selects are in code format. **pass**. `3000`, `0.0.0.0`, `CMD`, `ENTRYPOINT`, `PORT`, `$PORT`.
- R34: UI controls named by what they say, not colour or position. **pass**
- R35: UI frameworks are not named. **pass**. Node.js, Flask, and Gunicorn are server frameworks.
- R36: Cards use `DocCardList` with `{type, href, label, description}`. **pass**
- R37: Card titles are 2 to 5 words; descriptions are one line. **pass**
- R38: Shared prerequisite pages live in `docs/shared/`; prerequisites link to them and never repeat their steps. **fail**. `docs/shared/` does not exist, and both prerequisite cards link to `docs/products/` pages.
- R39: Internal links use the docs path (`/docs/...`), never the live product site. **fail**. Lines 20, 21, 29, 45 and 52 use `/products/...` with no `/docs/` prefix. Line 45 is also a broken target (see Check 3).
- R40: Link text says where the link goes, never "here". **pass**
- R41: No screenshots or other images. **pass**
- R42: Every card has a link. **pass**

## Tickets

### container-requirements-1: Add doc type
- **Type:** Add doc type
- **Title:** Add `doc_type` to the frontmatter
- **Problem:** Frontmatter (lines 1-8) has no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### container-requirements-2: Format fix
- **Type:** Format fix
- **Title:** Fix the title sentence, prerequisite links, step wording, and internal link prefixes
- **Problem:** Checklist items R6, R11, R30 and R39 fail (see Check 4 checklist).
- **Rule:** `how_to_format.md`, Title and description, Prerequisites, Steps; `writing_style.md`, Every doc, Words, Links and images.
- **Change:**
  - [ ] Line 14: replace the sentence with the description (line 5), or write a sentence that repeats it (R6).
  - [ ] Lines 20-21: change each href to `/docs/shared/<page>` after the shared pages in container-requirements-6 and -7 exist (R11, R38).
  - [ ] Lines 29, 37, 45: rewrite the steps in the imperative, addressing the reader as "you" (R30).
  - [ ] Lines 29, 45, 52: add the `/docs/` prefix to internal links (R39).
- **Done when:** Each checklist item is ticked and Check 4 passes on rules R6, R11, R30, R38 and R39.

### container-requirements-3: Missing goal step
- **Type:** Missing goal step
- **Title:** Add a final step that deploys the capsule and shows the running result
- **Problem:** Under `## Meet your container requirements`, the steps only list requirements. Line 45 (step 5) ends "...need the capsule **Network port** set to match the image.", with no visible result. The goal is to deploy and run a container that meets the requirements, and no step says to deploy or run it.
- **Rule:** `how_to_format.md`, Steps: "The last step **must** end with the reader seeing the goal." FORMAT.MD, Check 1: the steps must reach the goal.
- **Change:** Add a last step, after the requirement steps, that tells the reader to deploy the capsule and ends with what they see when it runs. Confirm the wording of the visible result against the product before publishing.
- **Done when:** The last step ends with the reader seeing the capsule deployed and running, and Check 1 passes.

### container-requirements-4: Remove content
- **Type:** Remove content
- **Title:** Delete the optional storage step
- **Problem:** Step 5 "**Optional storage**" (lines 43-45) is labelled remove. Storage is optional and not needed to meet the requirements.
- **Rule:** `how_to_format.md`, Steps: only actions needed to reach the goal. FORMAT.MD, Check 1 (How-to): remove-labelled content must not appear in Steps.
- **Change:** Delete step 5, including the Storage Capsule link. Keep the sentence "Published images that ignore `PORT` (for example `nginx` on port `80`) need the capsule **Network port** set to match the image" by moving it into step 1, since it is a requirement.
- **Done when:** No "Optional storage" step remains, the Steps list has no storage text, and the `nginx` requirement appears in step 1 or is otherwise in the Steps list.

### container-requirements-5: Broken link
- **Type:** Broken link
- **Title:** Fix the link to the storage capsule page
- **Problem:** Line 45 links to `/products/storage-capsule/deploy/`. No page exists in `docs/` for it.
- **Rule:** FORMAT.MD, Check 3: every internal link must point to a page in `docs/`.
- **Change:** Remove the link as part of container-requirements-4. If any link to storage is kept, point it at an existing page.
- **Done when:** No internal link on the page points to a missing page.

### shared-deploy-from-git
- **Type:** Shared page
- **Title:** Create the shared page for the Deploy from Git prerequisite
- **Problem:** The card at line 20 links to `/products/docker-capsule/git/deploy`, not to a shared page. `docs/shared/` does not exist.
- **Rule:** `how_to_format.md`, Prerequisites: "`href`: the shared page that explains how to do it ... link them as `/docs/shared/<page>`." FORMAT.MD, Check 2.
- **Change:** Create `docs/shared/deploy-from-git.md` (slug `/shared/deploy-from-git`). Outline: what a Git-built container needs to be ready for a Docker Capsule (a repository with a Dockerfile, connected to Code Capsules), then a link to `/docs/products/docker-capsule/git/deploy`. No content is moved out of this doc. Confirm the card is a prerequisite at all: the Deploy from Git guide is what the reader does after this page, and the How-to template has no Next steps section.
- **Done when:** `docs/shared/deploy-from-git.md` exists, and line 20 links to `/docs/shared/deploy-from-git`.

### shared-deploy-from-image
- **Type:** Shared page
- **Title:** Create the shared page for the Deploy from image prerequisite
- **Problem:** The card at line 21 links to `/products/docker-capsule/image/deploy`, not to a shared page. `docs/shared/` does not exist.
- **Rule:** `how_to_format.md`, Prerequisites: "`href`: the shared page that explains how to do it ... link them as `/docs/shared/<page>`." FORMAT.MD, Check 2.
- **Change:** Create `docs/shared/deploy-from-image.md` (slug `/shared/deploy-from-image`). Outline: what a public image needs to be ready for a Docker Capsule, then a link to `/docs/products/docker-capsule/image/deploy`. No content is moved out of this doc. Same prerequisite question as shared-deploy-from-git.
- **Done when:** `docs/shared/deploy-from-image.md` exists, and line 21 links to `/docs/shared/deploy-from-image`.

## Proposed outline

- Frontmatter: keep as is, add `doc_type: how-to`.
- `import DocCardList from '@theme/DocCardList';`
- `# Make Your Container Ready for Code Capsules`
- One sentence repeating the description.
- `## Prerequisites`: one DocCardList, with items linking `/docs/shared/deploy-from-git` and `/docs/shared/deploy-from-image`.
- `## Meet your container requirements`:
  1. Listen on the network port (keep the `nginx` sentence here).
  2. Bind to all interfaces.
  3. Start on launch.
  4. Read PORT.
  5. Deploy the capsule (new last step, ends with what the reader sees).
- `## Troubleshooting`: one `<details>` entry, "The capsule URL does not respond".

## Notes

- `reports/` and open pull requests were not checked for existing shared-page tickets, because this run was limited to the doc and `formats/`. Check them before publishing, so the two shared-page tickets are not duplicated.
- Link anchor `#network-port` on `configure.md` was not verified (only the page file was confirmed).
