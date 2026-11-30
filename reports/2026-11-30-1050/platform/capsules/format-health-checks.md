# Format report: health-checks

- **Run:** 2026-11-30-1050
- **Doc file:** `docs/platform/capsules/health-checks.md`
- **Doc type:** How-to guide (frontmatter `doc_type: how-to` matches the page)
- **Template used:** `formats/how_to_format.md`, with `formats/writing_style.md`
- **Feature and goal:** Configure Health Checks (GOAL: Expect to see the health check settings saved on the capsule)
- **Format check:** fail
- **Notes:** `DOCUMENTED_FEATURES.md` is not in the repo, so the goal above is taken from the run input. Git was not synced because the working tree has uncommitted changes.

## Content list (Check 1)

| # | Under heading | Instruction or statement | Label |
|---|---|---|---|
| 1 | Intro under `# Configure Health Checks` | Turn on an HTTP health check ... the health check settings are saved on the Capsule. | goal |
| 2 | `## Prerequisites` | Code Capsules account (card) | prerequisite |
| 3 | `## Prerequisites` | A Docker Capsule (card) | prerequisite |
| 4 | Step 1, **Open Config** | Open the Docker Capsule and click the **Config** tab. | goal |
| 5 | Step 2, **Set the health check** | In **Capsule Parameters**, click **Edit** next to **Runtime**. Set **Health Check** to **Automatic** and **Endpoint** to `/health`. | goal |
| 6 | Step 2, **Set the health check** | Your application must respond with HTTP status `200`–`399` on that path. | remove (a requirement on the app, not a step to save the settings) |
| 7 | Step 3, **Save the settings** | Click **Save**, then confirm. The capsule redeploys without a new build. | goal |
| 8 | Step 4, **Confirm the saved settings** | In **Capsule Parameters**, **Runtime** shows **Health Check** as **Automatic** and **Endpoint** as `/health`. | goal (last step, reader sees the goal) |
| 9 | `## Troubleshooting`, Replicas never become healthy | Add a `GET /health` route that returns `200` quickly. | troubleshooting (not a step) |
| 10 | `## Troubleshooting`, Replicas never become healthy | Do not protect `/health` with application login. | troubleshooting (not a step) |
| 11 | `## Troubleshooting`, Replicas never become healthy | See Configure a Docker Capsule for Manual timeout settings if startup takes longer than 10 seconds. | troubleshooting (link to another guide, outside Steps) |

## Check results

| Check | Applies to How-to | Status | Reason |
|---|---|---|---|
| Check 1: Content | yes | fail | Item 6 is labelled `remove` and sits inside `## Configure your health check`. Steps must contain only goal actions. |
| Check 2: Prerequisites | yes | pass | Both prerequisites are in `## Prerequisites` as cards. Neither is explained on the page. Both shared pages exist (see Check 3). |
| Check 3: Links | yes | pass | `/docs/shared/create-an-account`, `/docs/shared/deploy-a-docker-capsule` and `/docs/products/docker-capsule/configure` each exist in `docs/`. No images. |
| Check 4: Format and style | yes | fail | R15, R22 and R30 fail. All other rules pass. |

### Check 4 rule checklist

Sources: `how_to_format.md` (H), `writing_style.md` (W). The template is `how_to_format.md`.

| Rule | Source | Status | Decided by |
|---|---|---|---|
| R1 Sections are Title/description, `## Prerequisites`, `## <Verb> your <Thing>`, `## Troubleshooting`, in that order, with no others | H, Sections | pass | Headings at lines 18, 27, 45 |
| R2 `import DocCardList` directly after frontmatter | H, Title and description | pass | Line 12 |
| R3 One `#` title, with one or two sentences directly under it repeating the description | H, Title and description | pass | Lines 14 and 16 |
| R4 Nothing between the title and `## Prerequisites` | H, Title and description | pass | Line 16 then line 18 |
| R5 Prerequisites are one `DocCardList`, one item per prerequisite | H, Prerequisites | pass | Lines 20–25 |
| R6 Item `type` is always `'link'` | H, Prerequisites | pass | Lines 22–23 |
| R7 `href` points to `/docs/shared/<page>` | H, Prerequisites | pass | Lines 22–23 |
| R8 Label is one emoji, then two to four words | H, Prerequisites | pass | `Code Capsules account` (3), `A Docker Capsule` (3) |
| R9 Description is one line | H, Prerequisites | pass | Lines 22–23 |
| R10 Prerequisites are not explained on the page | H, Prerequisites | pass | Only the cards |
| R11 Steps heading is `## <Verb> your <Thing>` | H, Steps | pass | `## Configure your health check` |
| R12 Steps are one numbered list directly under the heading | H, Steps | pass | Lines 29–43 |
| R13 Each step title is bold on its first line, with no "Step N:" | H, Steps; W, Page pieces | pass | Lines 29, 33, 37, 41 |
| R14 Each step description is one to three short sentences | H, Steps | pass | Step 2 has three sentences (line 35) |
| R15 Steps contain only actions needed for the goal | H, Steps | fail | Line 35: "Your application must respond with HTTP status `200`–`399` on that path." is not an action the reader takes to save the settings |
| R16 Screens and controls named in bold | H, Steps | pass | **Capsule Parameters**, **Runtime**, **Edit**, **Save** are bold |
| R17 Steps have no images, tips or admonitions | H, Steps | pass | None present |
| R18 The last step ends with the reader seeing the goal | H, Steps | pass | Line 43 |
| R19 Troubleshooting has at least one entry | H, Troubleshooting | pass | Line 47 |
| R20 Each entry is one `<details>` block | H, Troubleshooting | pass | Lines 47–52 |
| R21 Summary is one line | H, Troubleshooting | pass | Line 48 |
| R22 Body is one or two sentences: cause, then fix | H, Troubleshooting | fail | Line 50 has three sentences: "quickly.", "login.", "seconds." |
| R23 Blank line after `</summary>` and before `</details>` | H, Troubleshooting | pass | Lines 49 and 51 |
| R24 Built-in pieces only: no custom components, CSS, inline `style` props or extra files | H, Built-in pieces | pass | Only `DocCardList` and `<details>` |
| R25 Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, all non-empty | W, Every doc | pass | Lines 2–9 |
| R26 Shared prerequisite pages live in `docs/shared/` and are linked, not repeated | W, Every doc | pass | Lines 22–23 |
| R27 Steps address the reader as "you" and use the imperative | W, Words | pass | Lines 31, 35, 39; step 4 description states the result and is not a step instruction |
| R28 No "simply", "just" or "easy" | W, Words | pass | Text absent |
| R29 UI labels are bold, exactly as on screen | W, Words | pass | All UI labels in lines 31–43 are bold |
| R30 Values the reader types or selects are in code format | W, Words | fail | Line 35: "Set **Health Check** to **Automatic**". `Automatic` is a selected value and is bold, not code. `/health` on the same line is correctly in code. |
| R31 UI controls are named by what they say or do, not by colour or position alone | W, Words | pass | Line 35: "click **Edit** next to **Runtime**" also names the control |
| R32 UI frameworks are not named | W, Words | pass | Text absent |
| R33 Cards for lists of links are `DocCardList`, not bullets | W, Page pieces | pass | Lines 20–25 |
| R34 Card title is two to five words | W, Page pieces | pass | See R8 |
| R35 Card description is one line | W, Page pieces | pass | Lines 22–23 |
| R36 Numbered step lists start with a bold title on its own line | W, Page pieces | pass | Lines 29–41 |
| R37 Troubleshooting entries are plain `<details>` blocks with no `style` prop | W, Page pieces | pass | Lines 47–52 |
| R38 Internal links use the docs path, not the live site | W, Links | pass | Lines 23, 50 |
| R39 Link text says where the link goes, not "here" | W, Links | pass | Line 50: "Configure a Docker Capsule" |
| R40 No screenshots or images | W, Links | pass | No `![` in the file |
| R41 One page is one doc type | W, Choose the doc type | pass | How-to only |

## Tickets

### health-checks-1: Remove content
- **Type:** Remove content
- **Title:** Remove the app-requirement sentence from step 2.
- **Problem:** Under `## Configure your health check`, step 2 **Set the health check** ends with: "Your application must respond with HTTP status `200`–`399` on that path." This is not an action needed to save the settings (Check 1, item 6, labelled `remove`).
- **Rule:** `how_to_format.md`, Steps: "Steps contain only the actions needed to reach the goal." Check 1, How-to goal steps: a `remove` instruction must not be inside `## Steps`.
- **Change:** Delete that sentence from step 2. Keep the `200`–`399` range in the troubleshooting fix (see health-checks-2) so the requirement is not lost.
- **Done when:** Step 2 has two sentences, no `200`–`399` text, and the troubleshooting entry states the `200`–`399` range.

### health-checks-2: Format fix
- **Type:** Format fix
- **Title:** Shorten the troubleshooting fix to two sentences and put Automatic in code format.
- **Problem:** Checklist items:
  1. Troubleshooting, **Replicas never become healthy**, body has three sentences: "Add a `GET /health` route that returns `200` quickly. Do not protect `/health` with application login. See [Configure a Docker Capsule](/docs/products/docker-capsule/configure) for Manual timeout settings if startup takes longer than 10 seconds." (R22)
  2. Step 2 sets "**Health Check** to **Automatic**". `Automatic` is a selected value and must be code format. (R30)
- **Rule:** `how_to_format.md`, Troubleshooting: "Body: one or two sentences, the cause and then the fix." `writing_style.md`, Words: "Put values the reader types or selects in code format."
- **Change:**
  1. Replace the body with two sentences, for example: "Add a `GET /health` route that returns `200`–`399` quickly, and do not protect it with application login. See [Configure a Docker Capsule](/docs/products/docker-capsule/configure) for Manual timeout settings if startup takes longer than 10 seconds." (Keep the link. Its target exists.)
  2. In step 2, change **Automatic** to `Automatic`.
- **Done when:** The troubleshooting body has exactly two sentences (R22 passes), and `Automatic` is in code format in step 2 (R30 passes).

## Proposed outline
- `# Configure Health Checks`
  - Intro: one or two sentences matching the description.
- `## Prerequisites`
  - Card: Code Capsules account (`/docs/shared/create-an-account`)
  - Card: A Docker Capsule (`/docs/shared/deploy-a-docker-capsule`)
- `## Configure your health check`
  1. **Open Config**: open the Docker Capsule and click **Config**.
  2. **Set the health check**: in **Capsule Parameters**, click **Edit** next to **Runtime**. Set **Health Check** to `Automatic` and **Endpoint** to `/health`.
  3. **Save the settings**: click **Save**, then confirm. The capsule redeploys without a new build.
  4. **Confirm the saved settings**: in **Capsule Parameters**, **Runtime** shows **Health Check** as **Automatic** and **Endpoint** as `/health`.
- `## Troubleshooting`
  - `<details>` **Replicas never become healthy**: two sentences, the `GET /health` fix with the `200`–`399` range, and a link to the Docker Capsule configure page.
