# Format report: configure

**Run:** 2026-11-30-1110
**Doc file:** `docs/products/docker-capsule/configure.md`
**Doc type:** how-to (frontmatter `doc_type: how-to`, matches the page)
**Template used:** `formats/how_to_format.md` (plus `formats/writing_style.md`)
**Feature and goal:** Configure a Docker Container (GOAL: Expect to see updated capsule parameters and environment variables saved)
**Format check:** fail

**Note on the goal:** `DOCUMENTED_FEATURES.md` does not exist in this repo, so the goal above is taken from the run brief.

**Note on sync:** `git fetch` ran. `git pull` was not run, because `docs/products/docker-capsule/configure.md` has uncommitted changes in the working tree. The doc was checked as it is on disk.

## Content list (Check 1)

1. Prerequisite card "Code Capsules account" (`/docs/shared/create-an-account`), under `## Prerequisites`: prerequisite
2. Prerequisite card "A Space" (`/docs/shared/create-a-space`), under `## Prerequisites`: prerequisite
3. Prerequisite card "Docker Capsule" (`/docs/shared/deploy-a-docker-capsule`), under `## Prerequisites`: prerequisite
4. Step 1 **Open Config**: "In your Space, open the Docker Capsule and click the **Config** tab.", under `## Configure your Docker container`: goal
5. Step 2 **Save the build parameters**: set **Docker File** and **Docker Build Context** under **Build**, under `## Configure your Docker container`: goal
6. Step 2 (cont.): "Click **Save**, then confirm. Saving rebuilds and deploys the capsule.", under `## Configure your Docker container`: goal
7. Step 3 **Save the runtime parameters**: set **Network port**, **Health Check**, **Endpoint** under **Runtime**, then click **Save**, under `## Configure your Docker container`: goal
8. Step 4 **Save the environment variables**: enter **Name** and **Value** in **Key/Val Editor**, click **Save**. End state: "The capsule restarts, and on **Config** the environment variables list shows your new names and values.", under `## Configure your Docker container`: goal. The end state covers environment variables only; it does not mention the saved capsule parameters from steps 2 and 3.
9. Troubleshooting entry "Changes did not save", under `## Troubleshooting`: allowed section, not a goal instruction

## Check results

| Check | Applies to how-to | Status | Reason |
|---|---|---|---|
| Step 1: Decide the doc type | yes | pass | `doc_type: how-to` is present and the page walks one task to one goal. |
| Check 1: Content (goal steps) | yes | fail | Steps 1 to 4 are all `goal`, all under `## Configure your Docker container`. The last step ends with the environment variables list only, so it does not show the reader the saved capsule parameters that the goal names. See configure-1. |
| Check 2: Prerequisites | yes | pass | All three prerequisites are in `## Prerequisites` as one `DocCardList`, one card each, linked to `/docs/shared/...` pages. Those pages exist (`docs/shared/create-an-account.md`, `create-a-space.md`, `deploy-a-docker-capsule.md`), and their slugs match the links. No shared page ticket is needed. |
| Check 3: Links | yes | pass | All three internal links resolve to pages in `docs/shared/`. The page has no images. No link points to the live product site. |
| Check 4: Format and style | yes | fail | Rule R19 fails. The other rules pass. See the checklist below. |

### Check 4 rule checklist

Rules come from `how_to_format.md` (H) and `writing_style.md` (W). Each rule is one line, numbered in order.

- H1: Use only built-in pieces. No custom components, CSS, inline `style` props, or other files. Doc uses only Markdown, `DocCardList`, and `<details>`. **pass**
- H2: Sections, in this order, and no others: Title and description, `## Prerequisites`, `## <Verb> your <Thing>`, `## Troubleshooting`. Doc headings are `## Prerequisites`, `## Configure your Docker container`, `## Troubleshooting`. **pass**
- H3: `import DocCardList from '@theme/DocCardList';` directly after the frontmatter, and one `#` title. Present, one `# Configure Your Docker Container`. **pass**
- H4: One or two sentences under the title repeat the description, and nothing else sits between the title and `## Prerequisites`. Two sentences, identical to the description. **pass**
- H5: Prerequisites are one `<DocCardList items={[...]} />` with one item per prerequisite. One `DocCardList` with three items. **pass**
- H6: Card `type` is always `'link'`. All three are `'link'`. **pass**
- H7: Card `href` is `/docs/shared/<page>`, never the live product site. All three match. **pass**
- H8: Card label is one emoji, then two to four words. "👤 Code Capsules account" (3 words), "📦 A Space" (2), "🛠️ Docker Capsule" (2). **pass**
- H9: Card description is one line. Each is one line. **pass**
- H10: Same prerequisite uses the same emoji as in the `writing_style.md` table. 👤 = create an account, 📦 = create a space, 🛠️ = how-to guide. **pass**
- H11: Prerequisites are not explained on the guide page. No explanation text. **pass**
- H12: Steps heading is `## <Verb> your <Thing>`. `## Configure your Docker container`. **pass**
- H13: Steps are one numbered list directly under the heading. Items 1 to 4, one list. **pass**
- H14: Each step item has a bold title alone on its first line. "**Open Config**", "**Save the build parameters**", "**Save the runtime parameters**", "**Save the environment variables**". **pass**
- H15: Step description is one to three short sentences, or a bulleted list when several values are entered on one screen. Step 2 has three terminal sentences plus a bullet list of two values. Step 3 has three terminal sentences plus a bullet list of three values. Step 4 has three terminal sentences plus a bullet list of two values. Step 1 has one. **pass**
- H16: Steps contain only actions needed to reach the goal. Judgement rule, not settled by a test. **pass**
- H17: Each step is one action or one screen, and visible screen names are in bold. "**Config**", "**Capsule Parameters**", "**Key/Val Editor**" are bold. **pass**
- H18: Steps contain no images, tips, or admonitions. None present. **pass**
- H19: The last step must end with the reader seeing the goal. Step 4 ends with "on **Config** the environment variables list shows your new names and values." The goal also names updated capsule parameters, which this ending does not show. **fail** (configure-1)
- H20: Troubleshooting has at least one entry. One entry. **pass**
- H21: Each troubleshooting entry is one `<details>` block. One block. **pass**
- H22: `<summary>` is one line. "Changes did not save". **pass**
- H23: Troubleshooting body is one or two sentences: cause, then fix. Two sentences. Judgement rule. **pass**
- H24: A blank line after `<summary>` and before `</details>`. Present. **pass**
- H25: Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, all non-empty. All present, `doc_version: drift`. **pass**
- W1: Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`. Same as H25. **pass**
- W2: One `#` title, with the description repeated directly under it. Same as H3 and H4. **pass**
- W3: `DocCardList` is imported between the frontmatter and the title. Same as H3. **pass**
- W4: Shared prerequisite pages live in `docs/shared/` and are linked, not repeated. Yes. **pass**
- W5: Address the reader as "you" and write steps in the imperative. "In your Space, open...", "Click **Save**, then confirm." **pass**
- W6: No "simply", "just", or "easy". Grep found none. **pass**
- W7: UI labels in bold, as on screen. Labels are bold. Exact screen wording cannot be checked from the repo. **pass** (judgement rule)
- W8: Values the reader types or selects are in code format. Defaults `/Dockerfile`, `/`, `3000` are in code format. **pass**
- W9: Controls are named by what they say or do, not by colour or position. "click **Edit** next to **Build**" names the label. **pass**
- W10: No UI framework names. None. **pass**
- W11: Card title is two to five words, description one line. Same as H8 and H9. **pass**
- W12: Card emoji comes from the emoji table. Same as H10. **pass**
- W13: Numbered-list step format: bold title alone on its first line, blank line, indented description, no "Step N:". Same as H14. **pass**
- W14: Troubleshooting uses plain `<details>` with no `style` prop. Plain. **pass**
- W15: Internal links use the docs path, never the live product site. Same as H7. **pass**
- W16: Link text says where the link goes, never "here". No "here" link text. **pass**
- W17: No screenshots or other images. None. **pass**
- W18: One page is one type. The page is one how-to. **pass**

## Tickets

### configure-1
- **Type:** Missing goal step
- **Title:** Make the last step show the saved capsule parameters as well as the environment variables.
- **Problem:** Under `## Configure your Docker container`, step 4 **Save the environment variables** ends with "The capsule restarts, and on **Config** the environment variables list shows your new names and values." The goal is "Expect to see updated capsule parameters and environment variables saved." The end state covers only the environment variables. Steps 2 and 3 save the build and runtime parameters but never show them as saved.
- **Rule:** `how_to_format.md`, Steps: "The last step **must** end with the reader seeing the goal." Check 1, How-to guide: goal steps must show what the reader should see when the goal is reached. This is also the Check 4 failure for rule H19.
- **Change:** In step 4's description, make the final sentence say that the **Config** tab shows the new **Build** and **Runtime** values under **Capsule Parameters**, along with the new environment variable names and values. Keep it to one sentence. Do not add a new step, and do not add images or tips.
- **Done when:** The last step names the saved capsule parameters (**Build** and **Runtime**) and the saved environment variables as what the reader sees on **Config**, and no step is added to or removed from the list.

## Proposed outline (Check 4 template)

- **Title and description:** `# Configure Your Docker Container`, with the description repeated under it. (Unchanged.)
- **`## Prerequisites`:** one `DocCardList` with the three cards: account, Space, Docker Capsule. (Unchanged.)
- **`## Configure your Docker container`:** one numbered list.
  1. **Open Config**
  2. **Save the build parameters**
  3. **Save the runtime parameters**
  4. **Save the environment variables**: last sentence updated per configure-1.
- **`## Troubleshooting`:** one `<details>` entry, "Changes did not save." (Unchanged.)
