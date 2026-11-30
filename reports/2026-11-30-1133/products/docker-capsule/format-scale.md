# Format report: scale

**Run timestamp:** 2026-11-30-1133
**Doc file:** docs/products/docker-capsule/scale.md
**Doc type:** how-to (frontmatter `doc_type` is missing; decided from the page)
**Template used:** formats/how_to_format.md (with formats/writing_style.md)
**Feature and goal:** Scale a Docker Container (GOAL: Expect to see new resources saved in the scale tab)
**Format check:** fail

## Content list (Check 1)

Labels: `goal` (inside steps), `prerequisite`, `remove`.

1. Have a Code Capsules account. Under `## Prerequisites`. Label: prerequisite.
2. Have a Space to deploy into. Under `## Prerequisites`. Label: prerequisite.
3. Create the Capsule first. Under `## Prerequisites`. Label: prerequisite.
4. Open the Capsule and select the **Scale** tab. Under `## Scale the Capsule`, step 1. Label: goal.
5. Click **Edit** and adjust **CPU**, **RAM**, **Storage**, or **Replicas**. Under `## Scale the Capsule`, step 2. Label: goal.
6. Click **Save** and confirm; the new resources show on **Scale**. Under `## Scale the Capsule`, step 3. Label: goal.
7. Check the message on the Scale tab (fix for "Save is disabled"). Under `## Troubleshooting`. Allowed there; not a step.

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content | yes | pass | All goal instructions (4 to 6) sit under `## Scale the Capsule`. No prerequisite or remove item sits inside steps. Step 3 ends with the reader seeing the new resources on **Scale**, which matches the goal. |
| Check 2: Prerequisites | yes | fail | The Docker Capsule card (item 3) links to `/products/docker-capsule/git/deploy`, a How-to guide, not a page in `docs/shared/`. Two shared pages it links to do not exist (see Check 3). |
| Check 3: Links | yes | fail | `/docs/shared/create-an-account` and `/docs/shared/create-a-space` point to files that do not exist (`docs/shared/` is absent). The Docker Capsule card href lacks the `/docs` prefix. `docs/products/docker-capsule/git/deploy.md` exists. |
| Check 4: Format and style | yes | fail | See rule checklist below (R1, R2, R3, R7, R8, R9). |

## Check 4 rule checklist

Rules come from how_to_format.md and writing_style.md, in order.

- R1 (how_to Sections): sections must be title/description, `## Prerequisites`, `## <Verb> your <Thing>`, `## Troubleshooting`, in that order, and no others. Doc: `## Prerequisites`, `## Scale the Capsule`, `## Troubleshooting`. Heading names are checked under R2. **pass** on order and presence.
- R2 (Steps heading): must be `## <Verb> your <Thing>`. Doc text: `## Scale the Capsule`. Missing "your". **fail**.
- R3 (Title and description): one `#` title; one or two sentences directly under it repeat the `description`. Doc: `# Scale your Scale` then "Change CPU, RAM, replicas, or storage for your Docker Capsule." Description is "Scale your Docker Capsule on Code Capsules by adding replicas or allocating more CPU, memory, and GPU as your application traffic grows." The two sentences differ. **fail**.
- R4 (Import): `import DocCardList from '@theme/DocCardList';` directly after frontmatter. **pass**.
- R5 (Nothing between title and Prerequisites): **pass**.
- R6 (Prerequisites are one DocCardList, one item per prerequisite): **pass**.
- R7 (Prerequisite href is a shared page `/docs/shared/<page>`): Doc text: `href: '/products/docker-capsule/git/deploy'`. **fail**.
- R8 (Internal links use the docs path): Doc text: `href: '/products/docker-capsule/git/deploy'`, no `/docs` prefix. **fail**.
- R9 (Label: one emoji, then two to four words; emoji from table): `👤 Code Capsules account`, `📦 A Space`, `🛠️ Docker Capsule`. All emoji are in the table. **pass**.
- R10 (Description is one line): **pass**.
- R11 (Prerequisite not explained on the page): **pass**.
- R12 (Steps are one numbered list directly under the heading, bold title on its own first line, no "Step N:"): **pass**.
- R13 (Step description is one to three short sentences): steps 1 to 3 have 1, 2 and 2 sentences. **pass**.
- R14 (Steps contain no images, tips, or admonitions): **pass**.
- R15 (Last step ends with the reader seeing the goal): Doc text: "The capsule redeploys or resizes with the new resources showing on **Scale**." **pass**.
- R16 (Troubleshooting has at least one entry; each is a `<details>` block with one-line `<summary>`, a one-to-two-sentence body, and a blank line after the summary): **pass**.
- R17 (Frontmatter declares `doc_type`): Doc text: "text absent". **fail**.
- R18 (Frontmatter has slug, title, description, sidebar_label, doc_version): **pass**.
- R19 (UI labels in bold as on screen): **pass**.
- R20 (Address reader as "you"; imperative steps; no "simply", "just", "easy"): **pass**.
- R21 (Cards for lists of links; shared prerequisite pages are linked, not repeated): covered by R7. **pass** on card shape.

## Tickets

### scale-1: Add doc type
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to the frontmatter.
- **Problem:** The frontmatter has no `doc_type`. Doc text: frontmatter lines `slug`, `title`, `description`, `sidebar_label`, `doc_version`.
- **Rule:** FORMAT.MD, Doc type frontmatter: every doc must declare `doc_type`.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The doc's frontmatter contains `doc_type: how-to`.

### scale-2: Fix the format of the scale guide
- **Type:** Format fix
- **Title:** Bring the Scale guide to the How-to template.
- **Problem:** Heading, description line, prerequisite links and the Docker Capsule card do not match the template (R2, R3, R7, R8).
- **Rule:** how_to_format.md, Steps, Title and description, Prerequisites; writing_style.md, Links and images.
- **Change:**
  - [ ] Change `## Scale the Capsule` to a `## <Verb> your <Thing>` heading, for example `## Scale your Capsule`.
  - [ ] Replace the line under `# Scale your Scale` ("Change CPU, RAM, replicas, or storage for your Docker Capsule.") with the same one or two sentences as the `description`, or change the `description` and the line so they match. Both should say what the reader sees at the end: the new resources saved on the **Scale** tab.
  - [ ] Change the `description` so it states the end state and matches the goal. It currently names GPU, which the steps do not cover.
  - [ ] Change the Docker Capsule card to a shared page once `shared-create-a-docker-capsule` exists (`/docs/shared/<page>`).
  - [ ] Change the `/products/docker-capsule/git/deploy` href to `/docs/...` until then (R8).
  - [ ] Point the `👤` and `📦` cards at the shared pages from scale-3 and scale-4 (they must exist before Check 3 passes).
- **Done when:** The format check reruns with R1 to R21 all `pass`, and every `href` in `## Prerequisites` resolves to a page in `docs/`.

### shared-create-an-account
- **Type:** Shared page
- **Title:** Create the shared page for creating an account.
- **Problem:** `## Prerequisites` links to `/docs/shared/create-an-account`, which does not exist (`docs/shared/` is absent).
- **Rule:** FORMAT.MD, Check 2 and Check 3; how_to_format.md, Prerequisites.
- **Change:** Create `docs/shared/create-an-account.md` with slug `/shared/create-an-account`. Outline: sign up for a Code Capsules account and open your Personal Team. Take the wording from the card's description line.
- **Done when:** `docs/shared/create-an-account.md` exists and the card link resolves.

### shared-create-a-space
- **Type:** Shared page
- **Title:** Create the shared page for creating a Space.
- **Problem:** `## Prerequisites` links to `/docs/shared/create-a-space`, which does not exist.
- **Rule:** FORMAT.MD, Check 2 and Check 3; how_to_format.md, Prerequisites.
- **Change:** Create `docs/shared/create-a-space.md` with slug `/shared/create-a-space`. Outline: create a Space to deploy into. Take the wording from the card's description line.
- **Done when:** `docs/shared/create-a-space.md` exists and the card link resolves.

### shared-create-a-docker-capsule
- **Type:** Shared page
- **Title:** Create the shared page for creating a Docker Capsule.
- **Problem:** The third prerequisite card links to the How-to guide `/products/docker-capsule/git/deploy`. How-to prerequisites must link to a shared page in `docs/shared/` (R7).
- **Rule:** how_to_format.md, Prerequisites: href must be a shared page.
- **Change:** Create `docs/shared/create-a-docker-capsule.md` with slug `/shared/create-a-docker-capsule`. Outline: create the Docker Capsule first, with a link to the deploy guide. The deploy guide was not read in this run, so the drafter takes the steps from it.
- **Done when:** `docs/shared/create-a-docker-capsule.md` exists and the Docker Capsule card links to it.

## Proposed outline

- `# <Title>` and the `description` line: same one or two sentences that say what the reader sees at the end (new resources saved on **Scale**).
- `## Prerequisites`: `DocCardList` with three cards, each `href` a `/docs/shared/...` page (create-an-account, create-a-space, create-a-docker-capsule).
- `## Scale your Capsule`: numbered steps.
  1. **Open Scale**
  2. **Edit resources**
  3. **Save**
- `## Troubleshooting`: one `<details>` entry, "Save is disabled".

## Not checked in this run

- `reports/` folders and open pull requests were not read, because the run limits forbid reading `reports/`. Existing tickets for the shared pages above may already exist and should be referenced instead of duplicated.
- `DOCUMENTED_FEATURES.md` was not read. The goal was taken from the run request.
